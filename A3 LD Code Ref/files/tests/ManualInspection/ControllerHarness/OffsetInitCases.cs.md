# tests/ManualInspection/ControllerHarness/OffsetInitCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | c50aa1a34144e9bacf020190ff616b2eb51c7fdd00bbb077f9d8910e79840ef8 |
| 파일 분류 | code |
| 원본 크기/행 | 15,694 bytes / 135 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/1903d56ff0dc2a6d8bc9.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–135 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunOffsetInitChecks | MethodDeclaration | L8–134 | System.Threading.Tasks.Task Program.RunOffsetInitChecks() |
| WithBase | LocalFunctionStatement | L10–10 | void WithBase(Program.FakeBackend, double, double) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunOffsetInitChecks` · L8–134

[tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:8–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L8-L134)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunOffsetInitChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | Check | candidate | OverloadResolutionFailure |
| 13 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | WithBase | candidate | OverloadResolutionFailure |
| 13 | Do | candidate | OverloadResolutionFailure |
| 13 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | f.Source.Values.Values.All | unresolved | None |
| 14 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 15 | True | candidate | OverloadResolutionFailure |
| 15 | c.Snapshot.CandidateRows.All | unresolved | None |
| 17 | Check | candidate | OverloadResolutionFailure |
| 19 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | WithBase | candidate | OverloadResolutionFailure |
| 19 | Do | candidate | OverloadResolutionFailure |
| 19 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 19 | Do | candidate | OverloadResolutionFailure |
| 19 | Do | candidate | OverloadResolutionFailure |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | f.CumulativeInitializations.SequenceEqual | unresolved | None |
| 20 | f.Source.Values.Values.All | unresolved | None |
| 21 | True | candidate | OverloadResolutionFailure |
| 21 | c.Snapshot.Points.All | unresolved | None |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | c.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 25 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | c.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 28 | Check | candidate | OverloadResolutionFailure |
| 30 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | WithBase | candidate | OverloadResolutionFailure |
| 30 | Do | candidate | OverloadResolutionFailure |
| 30 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 30 | Do | candidate | OverloadResolutionFailure |
| 31 | Throws | candidate | OverloadResolutionFailure |
| 31 | Do | candidate | OverloadResolutionFailure |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | f.Source.Values.Values.All | unresolved | None |
| 32 | Do | candidate | OverloadResolutionFailure |
| 32 | Do | candidate | OverloadResolutionFailure |
| 32 | True | candidate | OverloadResolutionFailure |
| 34 | Check | candidate | OverloadResolutionFailure |
| 36 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | True | candidate | OverloadResolutionFailure |
| 39 | Check | candidate | OverloadResolutionFailure |
| 41 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | True | candidate | OverloadResolutionFailure |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 47 | Check | candidate | OverloadResolutionFailure |
| 49 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | True | candidate | OverloadResolutionFailure |
| 53 | Check | candidate | OverloadResolutionFailure |
| 55 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 56 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 58 | Check | candidate | OverloadResolutionFailure |
| 60 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | WithBase | candidate | OverloadResolutionFailure |
| 60 | Do | candidate | OverloadResolutionFailure |
| 60 | StageLegacyInitDraft | candidate | OverloadResolutionFailure |
| 61 | Do | candidate | OverloadResolutionFailure |
| 61 | f.ExportedBundles.Single | unresolved | None |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | e.Values.Values.All | unresolved | None |
| 63 | Check | candidate | OverloadResolutionFailure |
| 65 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | WithBase | candidate | OverloadResolutionFailure |
| 65 | Do | candidate | OverloadResolutionFailure |
| 65 | Do | candidate | OverloadResolutionFailure |
| 66 | f.ExportedBundles.Single | unresolved | None |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | e.Values.Values.All | unresolved | None |
| 66 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 68 | Check | candidate | OverloadResolutionFailure |
| 70 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | WithBase | candidate | OverloadResolutionFailure |
| 70 | Do | candidate | OverloadResolutionFailure |
| 70 | f.Source.Points.ToDictionary | unresolved | None |
| 70 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 71 | Do | candidate | OverloadResolutionFailure |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | f.Source.Values.Values.All | unresolved | None |
| 72 | Do | candidate | OverloadResolutionFailure |
| 72 | Do | candidate | OverloadResolutionFailure |
| 72 | True | candidate | OverloadResolutionFailure |
| 72 | f.Source.Values.Values.All | unresolved | None |
| 72 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 74 | Check | candidate | OverloadResolutionFailure |
| 76 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | True | candidate | OverloadResolutionFailure |
| 79 | Check | candidate | OverloadResolutionFailure |
| 81 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 81 | StageLegacyInitDraft | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | True | candidate | OverloadResolutionFailure |
| 82 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 83 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | True | candidate | OverloadResolutionFailure |
| 83 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 85 | Check | candidate | OverloadResolutionFailure |
| 87 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 87 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 87 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 87 | System.Text.Encoding.UTF8.GetBytes | resolved · 동적 구현 선택 가능 | byte[] System.Text.Encoding.GetBytes(string) |
| 87 | File.WriteAllBytesAsync | unresolved | None |
| 88 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 88 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 89 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 89 | True | candidate | OverloadResolutionFailure |
| 89 | recovered.Any | candidate | OverloadResolutionFailure |
| 89 | File.ReadAllBytes(p).SequenceEqual | unresolved | None |
| 89 | File.ReadAllBytes | unresolved | None |
| 89 | fresh.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 91 | Check | candidate | OverloadResolutionFailure |
| 93 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | WithRun | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 93 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | candidate | OverloadResolutionFailure |
| 94 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 94 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 94 | File.ReadAllText(p).Contains | unresolved | None |
| 94 | File.ReadAllText | unresolved | None |
| 94 | File.ReadAllBytesAsync | unresolved | None |
| 94 | b.Snapshot.CandidateRows.ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.ToArray<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 95 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | True | candidate | OverloadResolutionFailure |
| 96 | a.Snapshot.CandidateRows.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiCandidateRow>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>) |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json").Any | candidate | OverloadResolutionFailure |
| 97 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 97 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 97 | File.ReadAllBytes(p).SequenceEqual | unresolved | None |
| 97 | File.ReadAllBytes | unresolved | None |
| 98 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | True | candidate | OverloadResolutionFailure |
| 100 | Check | candidate | OverloadResolutionFailure |
| 102 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | WithRun | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 102 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single | candidate | OverloadResolutionFailure |
| 103 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 103 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 103 | File.ReadAllText(p).Contains | unresolved | None |
| 103 | File.ReadAllText | unresolved | None |
| 103 | File.ReadAllBytesAsync | unresolved | None |
| 104 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | True | candidate | OverloadResolutionFailure |
| 106 | True | candidate | OverloadResolutionFailure |
| 106 | Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json").Any | candidate | OverloadResolutionFailure |
| 106 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 106 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 106 | File.ReadAllBytes(p).SequenceEqual | unresolved | None |
| 106 | File.ReadAllBytes | unresolved | None |
| 108 | Check | candidate | OverloadResolutionFailure |
| 110 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | new FileNotFoundException | resolved | System.IO.FileNotFoundException.FileNotFoundException(string?) |
| 112 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 112 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 114 | Check | candidate | OverloadResolutionFailure |
| 116 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 117 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 118 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 119 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | True | candidate | OverloadResolutionFailure |
| 120 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | True | candidate | OverloadResolutionFailure |
| 120 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 120 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 122 | Check | candidate | OverloadResolutionFailure |
| 124 | Loaded | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Archive | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | OpenFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Path.Combine | candidate | OverloadResolutionFailure |
| 125 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 125 | File.ReadAllBytesAsync | unresolved | None |
| 126 | f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 126 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 127 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:136 |
| 127 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Prepared | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 128 | File.WriteAllTextAsync | unresolved | None |
| 129 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 130 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | File.ReadAllBytes(native).SequenceEqual | unresolved | None |
| 130 | File.ReadAllBytes | unresolved | None |
| 131 | File.Delete | unresolved | None |
| 132 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | True | candidate | OverloadResolutionFailure |
| 132 | f.Executed.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | await | 비동기 완료를 기다립니다: await Check("offset_init_is_draft_without_file_save_move_or_active_baseline_change",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c); True(c.Snap |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_is_draft_without_file_save_move_or_active_baseline_change",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c); True(c.… |
| 13 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 13 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 13 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithBase(f) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&c.Snapshot.OffsetInitPending&&f.Saves==0&&f.Executed.Count==0&&f.Source.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(8,-5))) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(8,-5)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(8,-5) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CandidateRows.Count==f.Source.Points.Count&&c.Snapshot.CandidateRows.All(r=>r.FinalXUm==0&&r.FinalYUm==0)) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.All(r=>r.FinalXUm==0&&r.FinalYUm==0) |
| 17 | await | 비동기 완료를 기다립니다: await Check("offset_init_save_writes_whole_cumulative_replacement_and_clears_working_results",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c);aw |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_save_writes_whole_cumulative_replacement_and_clears_working_results",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c… |
| 19 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 19 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 19 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 19 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 19 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithBase(f) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.CumulativeInitializations.SequenceEqual([false])&&f.Source.Values.Values.All(v=>v==ST_MANUAL_OFFSET.Zero)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CumulativeInitializations.SequenceEqual([false]) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(v=>v==ST_MANUAL_OFFSET.Zero) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&c.Snapshot.Points.All(p=>p.WorkingXUm is null&&!p.IsProxy)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.WorkingXUm is null&&!p.IsProxy) |
| 23 | await | 비동기 완료를 기다립니다: await Check("offset_init_cancel_restores_previous_candidate_and_no_backend_save",async()=> { var(f,c)=await Loaded();await Prepared(c);var before=c.Snapshot.CandidateRows.ToArray();await StageLegacyInitDraft(c);await Do(c,EN_MANUA |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_cancel_restores_previous_candidate_and_no_backend_save",async()=> { var(f,c)=await Loaded();await Prepared(c);var before=c.Snapshot.CandidateRows.ToArray();await StageLegacyInitDraft(c);await Do(c,EN_M… |
| 25 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 25 | await | 비동기 완료를 기다립니다: await Loaded() |
| 25 | await | 비동기 완료를 기다립니다: await Prepared(c) |
| 25 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 25 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(c) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.ToArray() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 25 | local-declaration | 지역 변수를 선언합니다: var before=c.Snapshot.CandidateRows.ToArray(); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: before=c.Snapshot.CandidateRows.ToArray() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&c.Snapshot.CandidateRows.SequenceEqual(before)&&f.Saves==0&&f.Executed.Count==0) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.SequenceEqual(before) |
| 28 | await | 비동기 완료를 기다립니다: await Check("offset_init_failed_save_preserves_real_baseline_and_retryable_draft",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c);await Do(c,EN_ |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_failed_save_preserves_real_baseline_and_retryable_draft",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c);await Do(c… |
| 30 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 30 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 30 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 30 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithBase(f) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 31 | assignment | 값을 대상에 대입합니다: f.FailSave=true |
| 31 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&f.Saves==0&&f.Source.Values.Values.All(v=>v.XUm==8)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(v=>v.XUm==8) |
| 32 | assignment | 값을 대상에 대입합니다: f.FailSave=false |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&!c.Snapshot.IsOffsetEditPending) |
| 34 | await | 비동기 완료를 기다립니다: await Check("offset_init_stale_backend_blocks_save_and_keeps_draft",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate);f.Stale=true; await Throws(()=>Do(c,EN_MANUA |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_stale_backend_blocks_save_and_keeps_draft",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate);f.Stale=true; await Throws(()=>Do(c,EN_M… |
| 36 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 36 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 36 | await | 비동기 완료를 기다립니다: await Loaded() |
| 36 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 36 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 37 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==0&&c.Snapshot.IsOffsetEditPending&&f.Executed.Count==0) |
| 39 | await | 비동기 완료를 기다립니다: await Check("offset_init_pending_blocks_movement_new_measurement_copy_calculation_and_file_switch",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c); foreach(var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.Move, |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_pending_blocks_movement_new_measurement_copy_calculation_and_file_switch",async()=> { var(f,c)=await Loaded();await StageLegacyInitDraft(c); foreach(var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.M… |
| 41 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 41 | await | 비동기 완료를 기다립니다: await Loaded() |
| 41 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 42 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.Move,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,EN_MANUAL_INSPECTION_UI_ACTION. |
| 43 | assignment | 값을 대상에 대입합니다: ResultPath="synthetic.csv" |
| 43 | assignment | 값을 대상에 대입합니다: ReferenceKey="P1" |
| 43 | assignment | 값을 대상에 대입합니다: Reason="blocked pending replacement" |
| 43 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,action,["P1"],r=>r with{ResultPath="synthetic.csv",ReferenceKey="P1",Reason="blocked pending replacement"})) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,action,["P1"],r=>r with{ResultPath="synthetic.csv",ReferenceKey="P1",Reason="blocked pending replacement"})) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,action,["P1"],r=>r with{ResultPath="synthetic.csv",ReferenceKey="P1",Reason="blocked pending replacement"}) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&!c.Snapshot.IsReadOnly&&f.Executed.Count==0&&f.Saves==0) |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 45 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.CanApply) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&!c.Snapshot.IsReadOnly) |
| 47 | await | 비동기 완료를 기다립니다: await Check("offset_init_pending_file_workspace_cannot_return_until_save_or_cancel",async()=> { var(f,c)=await Loaded();var file=Archive(f,"init-pending-return",7);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.SourcePa |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_pending_file_workspace_cannot_return_until_save_or_cancel",async()=> { var(f,c)=await Loaded();var file=Archive(f,"init-pending-return",7);f.FileSources[file.SourcePath]=file;await OpenFile(c,file.Sour… |
| 49 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 49 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 49 | await | 비동기 완료를 기다립니다: await Loaded() |
| 49 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 49 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"init-pending-return",7) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 49 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"init-pending-return",7); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"init-pending-return",7) |
| 50 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&c.Snapshot.CanReturnToPreviousWorkspace&&f.Saves==0) |
| 51 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 51 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.CanReturnToPreviousWorkspace) |
| 53 | await | 비동기 완료를 기다립니다: await Check("offset_init_explicitly_retires_incomplete_measurement_but_can_reconnect_current_source",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_explicitly_retires_incomplete_measurement_but_can_reconnect_current_source",async()=> { var(f,c)=await Loaded();f.FailKey="P2";await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2… |
| 55 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 55 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 55 | await | 비동기 완료를 기다립니다: await Loaded() |
| 55 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 55 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&c.Snapshot.IsOffsetEditPending&&f.Saves==0) |
| 56 | assignment | 값을 대상에 대입합니다: var(readonlyBackend,readonlyController)=Fixture(readOnly:true) |
| 56 | await | 비동기 완료를 기다립니다: await Do(readonlyController,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 56 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(readonlyController) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture(readOnly:true) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(readonlyController,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(readonlyController) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(readonlyBackend.Saves==0&&readonlyController.Snapshot.IsOffsetEditPending&&!readonlyController.Snapshot.IsReadOnly) |
| 58 | await | 비동기 완료를 기다립니다: await Check("offset_bundle_export_of_init_is_draft_zero_and_never_saves_model",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c);c.ChooseFile=(_,_ |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_bundle_export_of_init_is_draft_zero_and_never_saves_model",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);await StageLegacyInitDraft(c);c.ChooseFile=… |
| 60 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 60 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>"synthetic-offset.a3offset.json" |
| 60 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 60 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithBase(f) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 61 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.ExportedBundles.Single() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(e.Draft&&!e.Initialize&&e.Values.Values.All(v=>v==ST_MANUAL_OFFSET.Zero)&&f.Saves==0&&c.Snapshot.IsOffsetEditPending) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Values.Values.All(v=>v==ST_MANUAL_OFFSET.Zero) |
| 61 | local-declaration | 지역 변수를 선언합니다: var e=f.ExportedBundles.Single(); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: e=f.ExportedBundles.Single() |
| 63 | await | 비동기 완료를 기다립니다: await Check("offset_bundle_export_of_active_values_does_not_readd_measurement_delta",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);c.ChooseFile=(_,_)=>"synthetic-offset.a3o |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_bundle_export_of_active_values_does_not_readd_measurement_delta",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);c.ChooseFile=(_,_)=>"synthetic-offset… |
| 65 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 65 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>"synthetic-offset.a3offset.json" |
| 65 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 65 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithBase(f) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.ExportedBundles.Single() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!e.Draft&&!e.Initialize&&e.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(8,-5))&&f.Saves==0) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(8,-5)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(8,-5) |
| 66 | local-declaration | 지역 변수를 선언합니다: var e=f.ExportedBundles.Single(); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: e=f.ExportedBundles.Single() |
| 68 | await | 비동기 완료를 기다립니다: await Check("offset_bundle_import_stages_absolute_values_and_waits_for_explicit_save",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);f.ImportedBundleValues=f.Source.Points.T |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_bundle_import_stages_absolute_values_and_waits_for_explicit_save",async()=> { var(f,c)=Fixture();WithBase(f);await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);f.ImportedBundleValues=f.Source.Poin… |
| 70 | assignment | 값을 대상에 대입합니다: var(f,c)=Fixture() |
| 70 | assignment | 값을 대상에 대입합니다: f.ImportedBundleValues=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(12,-7)) |
| 70 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>"synthetic-offset.a3offset.json" |
| 70 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithBase(f) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(12,-7)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(12,-7) |
| 71 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.IsOffsetEditPending&&!c.Snapshot.OffsetInitPending&&f.Saves==0&&f.Source.Values.Values.All(v=>v.XUm==8)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(v=>v.XUm==8) |
| 72 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 72 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves==1&&f.Source.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(12,-7))&&!c.Snapshot.IsOffsetEditPending) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Values.Values.All(v=>v==new ST_MANUAL_OFFSET(12,-7)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(12,-7) |
| 74 | await | 비동기 완료를 기다립니다: await Check("offset_bundle_cancelled_picker_never_stages_or_saves",async()=> { var(f,c)=await Loaded();c.ChooseFile=(_,_)=>null;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle);await Do(c,EN_MANUAL_INSPECTION_UI_ACTIO |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_bundle_cancelled_picker_never_stages_or_saves",async()=> { var(f,c)=await Loaded();c.ChooseFile=(_,_)=>null;await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle);await Do(c,EN_MANUAL_INSPECTION_UI_A… |
| 76 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 76 | assignment | 값을 대상에 대입합니다: c.ChooseFile=(_,_)=>null |
| 76 | await | 비동기 완료를 기다립니다: await Loaded() |
| 76 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle) |
| 76 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.ExportOffsetBundle) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.IsOffsetEditPending&&f.ExportedBundles.Count==0&&f.Saves==0&&f.Executed.Count==0) |
| 79 | await | 비동기 완료를 기다립니다: await Check("offset_init_zero_to_zero_saved_rows_are_explicit_initialized_gray_before_and_after_refresh",async()=> { var(f,c)=await Loaded();True(c.Snapshot.Points.All(p=>!p.HasAppliedOffset));await StageLegacyInitDraft(c);await D |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_init_zero_to_zero_saved_rows_are_explicit_initialized_gray_before_and_after_refresh",async()=> { var(f,c)=await Loaded();True(c.Snapshot.Points.All(p=>!p.HasAppliedOffset));await StageLegacyInitDraft(c);awa… |
| 81 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 81 | await | 비동기 완료를 기다립니다: await Loaded() |
| 81 | await | 비동기 완료를 기다립니다: await StageLegacyInitDraft(c) |
| 81 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 81 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p=>!p.HasAppliedOffset)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>!p.HasAppliedOffset) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageLegacyInitDraft(c) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Apply) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p=>p.HasAppliedOffset&&p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory&&p.AppliedLevel is null&&p.BaseXUm==0&&p.BaseYUm==0)) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.HasAppliedOffset&&p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory&&p.AppliedLevel is null&&p.BaseXUm==0&&p.BaseYUm==0) |
| 83 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p=>p.HasAppliedOffset&&p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory&&p.AppliedLevel is null&&p.BaseXUm==0&&p.BaseYUm==0)&&f.Saves==1&&f.Executed.Count==0) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p=>p.HasAppliedOffset&&p.IsMeasurementOffsetInitialized&&!p.HasMeasurementHistory&&p.AppliedLevel is null&&p.BaseXUm==0&&p.BaseYUm==0) |
| 85 | await | 비동기 완료를 기다립니다: await Check("corrupt_checkpoint_is_archived_as_exact_bytes_before_reconnect_and_fresh_measurement",async()=> { var(f,_)=await Loaded();var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single();var by |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("corrupt_checkpoint_is_archived_as_exact_bytes_before_reconnect_and_fresh_measurement",async()=> { var(f,_)=await Loaded();var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single();va… |
| 87 | assignment | 값을 대상에 대입합니다: var(f,_)=await Loaded() |
| 87 | await | 비동기 완료를 기다립니다: await Loaded() |
| 87 | await | 비동기 완료를 기다립니다: await File.WriteAllBytesAsync(path,bytes) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Text.Encoding.UTF8.GetBytes("{ invalid checkpoint: synthetic exact bytes\r\n") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllBytesAsync(path,bytes) |
| 87 | local-declaration | 지역 변수를 선언합니다: var path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(); |
| 87 | local-declaration | 지역 변수를 선언합니다: var bytes=System.Text.Encoding.UTF8.GetBytes("{ invalid checkpoint: synthetic exact bytes\r\n"); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: path=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single() |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.Text.Encoding.UTF8.GetBytes("{ invalid checkpoint: synthetic exact bytes\r\n") |
| 88 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 88 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(f.StateDirectory,false,false) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(fresh) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 88 | local-declaration | 지역 변수를 선언합니다: var fresh=new FakeBackend(f.StateDirectory,false,false); |
| 88 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(fresh); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new FakeBackend(f.StateDirectory,false,false) |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(fresh) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(recovered.Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes))&&fresh.Executed.SequenceEqual(["P1"])&&!c.Snapshot.IsReadOnly) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recovered.Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p).SequenceEqual(bytes) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.Executed.SequenceEqual(["P1"]) |
| 89 | local-declaration | 지역 변수를 선언합니다: var recovered=Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json"); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: recovered=Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json") |
| 91 | await | 비동기 완료를 기다립니다: await Check("reconnect_preserves_and_restores_target_frame_pending_candidate_checkpoint",async()=> { var(f,a)=await Loaded();f.Source=WithRun(f.Source,"RUN-TARGET");var b=new CManualInspectionController(f);await Do(b,EN_MANUAL_INS |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reconnect_preserves_and_restores_target_frame_pending_candidate_checkpoint",async()=> { var(f,a)=await Loaded();f.Source=WithRun(f.Source,"RUN-TARGET");var b=new CManualInspectionController(f);await Do(b,EN_MANUAL… |
| 93 | assignment | 값을 대상에 대입합니다: var(f,a)=await Loaded() |
| 93 | assignment | 값을 대상에 대입합니다: f.Source=WithRun(f.Source,"RUN-TARGET") |
| 93 | await | 비동기 완료를 기다립니다: await Loaded() |
| 93 | await | 비동기 완료를 기다립니다: await Do(b,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 93 | await | 비동기 완료를 기다립니다: await Prepared(b) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithRun(f.Source,"RUN-TARGET") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(b,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(b) |
| 93 | local-declaration | 지역 변수를 선언합니다: var b=new CManualInspectionController(f); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: b=new CManualInspectionController(f) |
| 94 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(target) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(p=>File.ReadAllText(p).Contains("RUN-TARGET")) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(p).Contains("RUN-TARGET") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(p) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(target) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Snapshot.CandidateRows.ToArray() |
| 94 | local-declaration | 지역 변수를 선언합니다: var target=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(p=>File.ReadAllText(p).Contains("RUN-TARGET")); |
| 94 | local-declaration | 지역 변수를 선언합니다: var bytes=await File.ReadAllBytesAsync(target); |
| 94 | local-declaration | 지역 변수를 선언합니다: var rows=b.Snapshot.CandidateRows.ToArray(); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: target=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(p=>File.ReadAllText(p).Contains("RUN-TARGET")) |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await File.ReadAllBytesAsync(target) |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: rows=b.Snapshot.CandidateRows.ToArray() |
| 95 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 95 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.Snapshot.RunId=="RUN-TARGET"&&a.Snapshot.CandidateRows.SequenceEqual(rows)&&!a.Snapshot.CanApply&&f.Executed.Count==0) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.Snapshot.CandidateRows.SequenceEqual(rows) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json").Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes))) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json").Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p).SequenceEqual(bytes) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p) |
| 98 | assignment | 값을 대상에 대입합니다: f.Stale=false |
| 98 | await | 비동기 완료를 기다립니다: await Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Validate) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.Snapshot.CanApply&&f.Saves==0) |
| 100 | await | 비동기 완료를 기다립니다: await Check("reconnect_preserves_and_restores_target_frame_partial_measurement_without_auto_resume",async()=> { var(f,a)=await Loaded();f.Source=WithRun(f.Source,"RUN-PARTIAL-TARGET");var b=new CManualInspectionController(f);await |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reconnect_preserves_and_restores_target_frame_partial_measurement_without_auto_resume",async()=> { var(f,a)=await Loaded();f.Source=WithRun(f.Source,"RUN-PARTIAL-TARGET");var b=new CManualInspectionController(f);a… |
| 102 | assignment | 값을 대상에 대입합니다: var(f,a)=await Loaded() |
| 102 | assignment | 값을 대상에 대입합니다: f.Source=WithRun(f.Source,"RUN-PARTIAL-TARGET") |
| 102 | assignment | 값을 대상에 대입합니다: f.FailKey="P2" |
| 102 | await | 비동기 완료를 기다립니다: await Loaded() |
| 102 | await | 비동기 완료를 기다립니다: await Do(b,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 102 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(b,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WithRun(f.Source,"RUN-PARTIAL-TARGET") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(b,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(b,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"])) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(b,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1","P2"]) |
| 102 | local-declaration | 지역 변수를 선언합니다: var b=new CManualInspectionController(f); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: b=new CManualInspectionController(f) |
| 103 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(target) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(p=>File.ReadAllText(p).Contains("RUN-PARTIAL-TARGET")) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(p).Contains("RUN-PARTIAL-TARGET") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(p) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(target) |
| 103 | local-declaration | 지역 변수를 선언합니다: var target=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(p=>File.ReadAllText(p).Contains("RUN-PARTIAL-TARGET")); |
| 103 | local-declaration | 지역 변수를 선언합니다: var bytes=await File.ReadAllBytesAsync(target); |
| 103 | local-declaration | 지역 변수를 선언합니다: var executed=f.Executed.Count; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: target=Directory.GetFiles(Path.Combine(f.StateDirectory,"Sessions"),"*.json").Single(p=>File.ReadAllText(p).Contains("RUN-PARTIAL-TARGET")) |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await File.ReadAllBytesAsync(target) |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: executed=f.Executed.Count |
| 104 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 104 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(a,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.Snapshot.RunId=="RUN-PARTIAL-TARGET"&&a.Snapshot.HasIncomplete&&a.Snapshot.CompletedCount==1&&a.Snapshot.RemainingCount==1&&f.Executed.Count==executed&&f.Saves==0) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json").Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes))) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json").Any(p=>File.ReadAllBytes(p).SequenceEqual(bytes)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(Path.Combine(f.StateDirectory,"Recovery"),"checkpoint-*.json") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p).SequenceEqual(bytes) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p) |
| 108 | await | 비동기 완료를 기다립니다: await Check("missing_selected_result_file_reconnects_current_geometry_and_accepts_fresh_measurement",async()=> { var(f,c)=await Loaded();var file=Archive(f,"removed-before-action",7);f.FileSources[file.SourcePath]=file;await OpenF |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("missing_selected_result_file_reconnects_current_geometry_and_accepts_fresh_measurement",async()=> { var(f,c)=await Loaded();var file=Archive(f,"removed-before-action",7);f.FileSources[file.SourcePath]=file;await O… |
| 110 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 110 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 110 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 110 | await | 비동기 완료를 기다립니다: await Loaded() |
| 110 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"removed-before-action",7) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 110 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"removed-before-action",7); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"removed-before-action",7) |
| 111 | assignment | 값을 대상에 대입합니다: f.LoadHook=(loaded,_)=>{if(loaded.SourcePath==file.SourcePath){f.Stale=false;throw new FileNotFoundException("Synthetic selected result disappeared.");}return Task.CompletedTask;} |
| 111 | assignment | 값을 대상에 대입합니다: f.Stale=false |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileNotFoundException("Synthetic selected result disappeared.") |
| 111 | if | 조건에 따라 분기합니다: if (loaded.SourcePath==file.SourcePath) |
| 111 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 111 | throw | 예외를 발생/전달합니다: throw new FileNotFoundException("Synthetic selected result disappeared."); |
| 112 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&!c.Snapshot.IsReadOnly&&c.Snapshot.SourcePath==file.SourcePath&&c.Snapshot.Points.Single(p=>p.Key=="P1").Source=="MEASURED") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 114 | await | 비동기 완료를 기다립니다: await Check("old_recipe_selected_file_falls_back_to_new_model_with_reconfirmation_before_motion",async()=> { var(f,c)=await Loaded();var file=Archive(f,"previous-model-file",7);f.FileSources[file.SourcePath]=file;await OpenFile(c, |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("old_recipe_selected_file_falls_back_to_new_model_with_reconfirmation_before_motion",async()=> { var(f,c)=await Loaded();var file=Archive(f,"previous-model-file",7);f.FileSources[file.SourcePath]=file;await OpenFil… |
| 116 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 116 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 116 | await | 비동기 완료를 기다립니다: await Loaded() |
| 116 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"previous-model-file",7) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 116 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"previous-model-file",7); |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"previous-model-file",7) |
| 117 | assignment | 값을 대상에 대입합니다: RecipeId="QB" |
| 117 | assignment | 값을 대상에 대입합니다: RunId="RUN-QB" |
| 117 | assignment | 값을 대상에 대입합니다: CoordinateSignature="COORD-QB" |
| 117 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Context=context,Points=f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray()} |
| 117 | assignment | 값을 대상에 대입합니다: Context=context |
| 117 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray() |
| 117 | assignment | 값을 대상에 대입합니다: XMm=p.XMm+1 |
| 117 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"} |
| 117 | assignment | 값을 대상에 대입합니다: RecipeId="QB" |
| 117 | assignment | 값을 대상에 대입합니다: RunId="RUN-QB" |
| 117 | assignment | 값을 대상에 대입합니다: CoordinateSignature="COORD-QB" |
| 117 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}) |
| 117 | local-declaration | 지역 변수를 선언합니다: var context=f.Source.Context with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: context=f.Source.Context with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"} |
| 118 | assignment | 값을 대상에 대입합니다: f.LoadHook=(loaded,_)=>{if(loaded.SourcePath==file.SourcePath){f.Stale=false;throw new InvalidOperationException("Synthetic old file belongs to previous Recipe.");}return Task.CompletedTask;} |
| 118 | assignment | 값을 대상에 대입합니다: f.Stale=false |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Synthetic old file belongs to previous Recipe.") |
| 118 | if | 조건에 따라 분기합니다: if (loaded.SourcePath==file.SourcePath) |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 118 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Synthetic old file belongs to previous Recipe."); |
| 119 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"])) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RecipeId=="QB"&&c.Snapshot.SourcePath.Length==0&&f.Executed.Count==0&&!c.Snapshot.IsReadOnly) |
| 120 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Executed.SequenceEqual(["P1"])&&c.Snapshot.Points.Single(p=>p.Key=="P1").Source=="MEASURED"&&f.Saves==0) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p=>p.Key=="P1") |
| 122 | await | 비동기 완료를 기다립니다: await Check("failed_file_to_model_reconnect_keeps_file_mode_and_native_checkpoint_until_recovery_succeeds",async()=> { var(f,c)=await Loaded();var file=Archive(f,"recovery-write-failure",7);f.FileSources[file.SourcePath]=file;awai |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("failed_file_to_model_reconnect_keeps_file_mode_and_native_checkpoint_until_recovery_succeeds",async()=> { var(f,c)=await Loaded();var file=Archive(f,"recovery-write-failure",7);f.FileSources[file.SourcePath]=file;… |
| 124 | assignment | 값을 대상에 대입합니다: var(f,c)=await Loaded() |
| 124 | assignment | 값을 대상에 대입합니다: f.FileSources[file.SourcePath]=file |
| 124 | await | 비동기 완료를 기다립니다: await Loaded() |
| 124 | await | 비동기 완료를 기다립니다: await OpenFile(c,file.SourcePath) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Loaded() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Archive(f,"recovery-write-failure",7) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenFile(c,file.SourcePath) |
| 124 | local-declaration | 지역 변수를 선언합니다: var file=Archive(f,"recovery-write-failure",7); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: file=Archive(f,"recovery-write-failure",7) |
| 125 | await | 비동기 완료를 기다립니다: await File.ReadAllBytesAsync(native) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Sessions",CManualInspectionBackend.Digest($"{n.RecipeId}&#124;{n.RunId}&#124;{n.CoordinateSignature}&#124;{n.RevisionId}")+".json") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest($"{n.RecipeId}&#124;{n.RunId}&#124;{n.CoordinateSignature}&#124;{n.RevisionId}") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytesAsync(native) |
| 125 | local-declaration | 지역 변수를 선언합니다: var n=f.Source.Context; |
| 125 | local-declaration | 지역 변수를 선언합니다: var native=Path.Combine(f.StateDirectory,"Sessions",CManualInspectionBackend.Digest($"{n.RecipeId}&#124;{n.RunId}&#124;{n.CoordinateSignature}&#124;{n.RevisionId}")+".json"); |
| 125 | local-declaration | 지역 변수를 선언합니다: var nativeBytes=await File.ReadAllBytesAsync(native); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: n=f.Source.Context |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: native=Path.Combine(f.StateDirectory,"Sessions",CManualInspectionBackend.Digest($"{n.RecipeId}&#124;{n.RunId}&#124;{n.CoordinateSignature}&#124;{n.RevisionId}")+".json") |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: nativeBytes=await File.ReadAllBytesAsync(native) |
| 126 | assignment | 값을 대상에 대입합니다: RecipeId="QB" |
| 126 | assignment | 값을 대상에 대입합니다: RunId="RUN-QB" |
| 126 | assignment | 값을 대상에 대입합니다: CoordinateSignature="COORD-QB" |
| 126 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Context=context,Points=f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray()} |
| 126 | assignment | 값을 대상에 대입합니다: Context=context |
| 126 | assignment | 값을 대상에 대입합니다: Points=f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray() |
| 126 | assignment | 값을 대상에 대입합니다: XMm=p.XMm+1 |
| 126 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"} |
| 126 | assignment | 값을 대상에 대입합니다: RecipeId="QB" |
| 126 | assignment | 값을 대상에 대입합니다: RunId="RUN-QB" |
| 126 | assignment | 값을 대상에 대입합니다: CoordinateSignature="COORD-QB" |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}).ToArray() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p with{XMm=p.XMm+1,OriginalMeasurement=p.OriginalMeasurement! with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}}) |
| 126 | local-declaration | 지역 변수를 선언합니다: var context=f.Source.Context with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"}; |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: context=f.Source.Context with{RecipeId="QB",RunId="RUN-QB",CoordinateSignature="COORD-QB"} |
| 127 | await | 비동기 완료를 기다립니다: await Do(target,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 127 | await | 비동기 완료를 기다립니다: await Prepared(target) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(target,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepared(target) |
| 127 | local-declaration | 지역 변수를 선언합니다: var target=new CManualInspectionController(f); |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: target=new CManualInspectionController(f) |
| 128 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 128 | await | 비동기 완료를 기다립니다: await File.WriteAllTextAsync(recovery,"synthetic file prevents creating Recovery directory") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory,"Recovery") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllTextAsync(recovery,"synthetic file prevents creating Recovery directory") |
| 128 | local-declaration | 지역 변수를 선언합니다: var recovery=Path.Combine(f.StateDirectory,"Recovery"); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: recovery=Path.Combine(f.StateDirectory,"Recovery") |
| 129 | assignment | 값을 대상에 대입합니다: f.LoadHook=(loaded,_)=>{if(loaded.SourcePath==file.SourcePath){f.Stale=false;throw new InvalidOperationException("Synthetic file belongs to former model.");}return Task.CompletedTask;} |
| 129 | assignment | 값을 대상에 대입합니다: f.Stale=false |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Synthetic file belongs to former model.") |
| 129 | if | 조건에 따라 분기합니다: if (loaded.SourcePath==file.SourcePath) |
| 129 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 129 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Synthetic file belongs to former model."); |
| 130 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RecipeId=="QA"&&c.Snapshot.SourcePath==file.SourcePath&&c.Snapshot.CanReturnToPreviousWorkspace&&f.Executed.Count==0&&File.ReadAllBytes(native).SequenceEqual(nativeBytes)) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(native).SequenceEqual(nativeBytes) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(native) |
| 131 | assignment | 값을 대상에 대입합니다: f.Stale=true |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Delete(recovery) |
| 132 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 132 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"])) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Move,["P1"]) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["P1"]) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.RecipeId=="QB"&&f.Executed.SequenceEqual(["P1"])&&f.Saves==0) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Executed.SequenceEqual(["P1"]) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunOffsetInitChecks"]
 N0["L42 foreach"]
 M -->|포함| N0
 N1["L111 if"]
 M -->|포함| N1
 N2["L118 if"]
 M -->|포함| N2
 N3["L129 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `WithBase` · L10–10

[tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void WithBase(Program.FakeBackend, double, double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/OffsetInitCases.cs:125:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.FakeBackend | None | False /  |
| x | double | None | True / 8 |
| y | double | None | True / -5 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | f.Source.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 10 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 10 | f.Source.Points.Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 10 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with{Values=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(x,y)),AppliedOffsetKeys=f.Source.Points.Select(p=>p.Key).ToHashSet()} |
| 10 | assignment | 값을 대상에 대입합니다: Values=f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(x,y)) |
| 10 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys=f.Source.Points.Select(p=>p.Key).ToHashSet() |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(x,y)) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(x,y) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key).ToHashSet() |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p=>p.Key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/OffsetInitCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
