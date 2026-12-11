# tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 23d2b04914280ce64f0ab429a57f692331db5cfac648e4f9ad7441d8ac8f6301 |
| 파일 분류 | code |
| 원본 크기/행 | 15,327 bytes / 136 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/7b7ec60a1f527f824aec.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–136 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| CellCsvWorkflow | MethodDeclaration | L10–23 | int Program.CellCsvWorkflow() |
| CellCsvState | MethodDeclaration | L25–47 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.CellCsvState() |
| CellCsvMenu | MethodDeclaration | L48–49 | MenuItem[] Program.CellCsvMenu(Drilling.UI.Views.CManualInspectionView) |
| RunCellCsvMenuCases | MethodDeclaration | L51–80 | void Program.RunCellCsvMenuCases(System.Collections.Generic.List<object>) |
| RunCellScopedBulkCases | MethodDeclaration | L82–112 | void Program.RunCellScopedBulkCases(System.Collections.Generic.List<object>) |
| Bulk | LocalFunctionStatement | L88–88 | void Bulk() |
| RunAbsoluteReferenceUiCases | MethodDeclaration | L114–135 | void Program.RunAbsoluteReferenceUiCases(System.Collections.Generic.List<object>) |
| Copy | LocalFunctionStatement | L123–123 | void Copy() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `CellCsvWorkflow` · L10–23

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:10–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L10-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.CellCsvWorkflow() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 13 | RunCellCsvMenuCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | RunCellScopedBulkCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | RunAbsoluteReferenceUiCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 15 | new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictionary | candidate | OverloadResolutionFailure |
| 16 | Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 16 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 16 | System.Security.Cryptography.SHA256.HashData | candidate | OverloadResolutionFailure |
| 16 | File.ReadAllBytes | unresolved | None |
| 16 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 17 | File.WriteAllText | unresolved | None |
| 17 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 17 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 21 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 22 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 12 | local-declaration | 지역 변수를 선언합니다: var observations = new List<object>(); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: observations = new List<object>() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCellCsvMenuCases(observations) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCellScopedBulkCases(observations) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunAbsoluteReferenceUiCases(observations) |
| 13 | try | 예외 처리 범위입니다: try |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_unexpected_exception", false, error.ToString()) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 14 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictionar… |
| 15 | local-declaration | 지역 변수를 선언합니다: var hashes = new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictio |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: hashes = new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictionary |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))).ToLowerInvariant() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path))) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource, path)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource, path) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-cell-csv-workflow-results.json") |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-cell-csv-workflow-results.json"), JsonSerializer.Serialize(new { passed = _failures == 0, tests = Checks.Count, failures = _failures, checks = Checks, observations, sourceHashe… |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { passed = _failures == 0, tests = Checks.Count, failures = _failures, checks = Checks, observations, sourceHashes = hashes, scope = "Actual source-linked WPF with immutable synthetic records… |
| 21 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Cell CSV workflow UI: {Checks.Count - _failures}/{Checks.Count}") |
| 22 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellCsvWorkflow"]
 N0["L13 try"]
 M -->|포함| N0
 N1["L14 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellCsvState` · L25–47

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:25–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L25-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.CellCsvState() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | new[] { source.Points[1], source.Points[2], source.Points[81], source.Points[82] } .Select((point, i) => point with { WorkingJudge = i == 3 ? "NG" : "OK", OriginalJudge = i == 3 ? "NG" : "OK", WorkingXUm = 2, WorkingYUm = 1, OriginalXUm = 2, OriginalYUm = 1, IsMasked = false, IsProxy = false, IsOperatorResult = false, IsMeasurementOffsetInitialized… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 27 | new[] { source.Points[1], source.Points[2], source.Points[81], source.Points[82] } .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 39 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToDictionary<Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>, System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiOffset>) |
| 39 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 40 | points.Select(point => point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 40 | points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 40 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 42 | new string | resolved | string.String(char, int) |
| 44 | new Dictionary<int, int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 45 | new Dictionary<int, string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(160) |
| 27 | local-declaration | 지역 변수를 선언합니다: var source = Snapshot(160); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: source = Snapshot(160) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { source.Points[1], source.Points[2], source.Points[81], source.Points[82] } .Select((point, i) => point with { WorkingJudge = i == 3 ? "NG" : "OK", OriginalJudge = i == 3 ? "NG" : "OK", WorkingXUm = 2, WorkingYUm … |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { source.Points[1], source.Points[2], source.Points[81], source.Points[82] } .Select((point, i) => point with { WorkingJudge = i == 3 ? "NG" : "OK", OriginalJudge = i == 3 ? "NG" : "OK", WorkingXUm = 2, WorkingYUm … |
| 27 | local-declaration | 지역 변수를 선언합니다: var points = new[] { source.Points[1], source.Points[2], source.Points[81], source.Points[82] } .Select((point, i) => point with { WorkingJudge = i == 3 ? "NG" : "OK", OriginalJudge = i == 3 ? "NG" : "OK", WorkingXUm = 2, WorkingY |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: points = new[] { source.Points[1], source.Points[2], source.Points[81], source.Points[82] } .Select((point, i) => point with { WorkingJudge = i == 3 ? "NG" : "OK", OriginalJudge = i == 3 ? "NG" : "OK", WorkingXUm = 2, WorkingYUm = |
| 30 | assignment | 값을 대상에 대입합니다: WorkingJudge = i == 3 ? "NG" : "OK" |
| 30 | assignment | 값을 대상에 대입합니다: OriginalJudge = i == 3 ? "NG" : "OK" |
| 30 | assignment | 값을 대상에 대입합니다: WorkingXUm = 2 |
| 30 | assignment | 값을 대상에 대입합니다: WorkingYUm = 1 |
| 30 | assignment | 값을 대상에 대입합니다: OriginalXUm = 2 |
| 30 | assignment | 값을 대상에 대입합니다: OriginalYUm = 1 |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 3 ? "NG" : "OK" |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 3 ? "NG" : "OK" |
| 31 | assignment | 값을 대상에 대입합니다: IsMasked = false |
| 31 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 31 | assignment | 값을 대상에 대입합니다: IsOperatorResult = false |
| 31 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 31 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 32 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 32 | assignment | 값을 대상에 대입합니다: BaseXUm = i == 0 ? 7 : 100 + i |
| 32 | assignment | 값을 대상에 대입합니다: BaseYUm = i == 0 ? -4 : 200 + i |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 0 ? 7 : 100 + i |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 0 ? -4 : 200 + i |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm = 2 |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm = 1 |
| 34 | assignment | 값을 대상에 대입합니다: ReferenceValueKind = "MEASURED" |
| 34 | assignment | 값을 대상에 대입합니다: ReferenceValueJudge = i == 3 ? "NG" : "OK" |
| 34 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason = "" |
| 34 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 34 | assignment | 값을 대상에 대입합니다: CandidateXUm = null |
| 34 | assignment | 값을 대상에 대입합니다: CandidateYUm = null |
| 34 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 3 ? "NG" : "OK" |
| 36 | return | 호출자에게 값 또는 제어를 반환합니다: return source with { Version = 700, RecipeId = "CELL_CSV_QA", RunId = "CELL_CSV_RUN", Points = points, HasFinalOffsetSnapshot = true, FinalOffsetPoints = points.ToDictionary(point => point.Key, point => new CManualInspectionUiOffs |
| 38 | assignment | 값을 대상에 대입합니다: Version = 700 |
| 38 | assignment | 값을 대상에 대입합니다: RecipeId = "CELL_CSV_QA" |
| 38 | assignment | 값을 대상에 대입합니다: RunId = "CELL_CSV_RUN" |
| 38 | assignment | 값을 대상에 대입합니다: Points = points |
| 38 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot = true |
| 39 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints = points.ToDictionary(point => point.Key, point => new CManualInspectionUiOffset(point.BaseXUm, point.BaseYUm)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(point => point.Key, point => new CManualInspectionUiOffset(point.BaseXUm, point.BaseYUm)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(point.BaseXUm, point.BaseYUm) |
| 40 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys = points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 40 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys = new HashSet<string>() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key).ToHashSet(StringComparer.Ordinal) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(point => point.Key) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 41 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId = "CSV-BEFORE" |
| 41 | assignment | 값을 대상에 대입합니다: ActiveRevisionId = "B-BEFORE" |
| 41 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName = "20261124_reviewoffset.csv" |
| 42 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath = @"C:\SyntheticOnly\Config\RECIPE\CELL_CSV_QA_reviewoffset\20261124_reviewoffset.csv" |
| 42 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256 = new string('a', 64) |
| 42 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount = 4 |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('a', 64) |
| 43 | assignment | 값을 대상에 대입합니다: CanBulkApply = true |
| 43 | assignment | 값을 대상에 대입합니다: BulkEligibleCount = 3 |
| 43 | assignment | 값을 대상에 대입합니다: BulkSummaryText = "모델 전체 3점 · Cell 1은 2점, Cell 2는 1점" |
| 44 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts = new Dictionary<int, int> { [1] = 2, [2] = 1 } |
| 44 | assignment | 값을 대상에 대입합니다: [1] = 2 |
| 44 | assignment | 값을 대상에 대입합니다: [2] = 1 |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, int> { [1] = 2, [2] = 1 } |
| 45 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts = new Dictionary<int, string> { [1] = "Cell 1 · 보정 대상 2 · 다른 Cell 제외", [2] = "Cell 2 · 보정 대상 1 · NG 1" } |
| 45 | assignment | 값을 대상에 대입합니다: [1] = "Cell 1 · 보정 대상 2 · 다른 Cell 제외" |
| 45 | assignment | 값을 대상에 대입합니다: [2] = "Cell 2 · 보정 대상 1 · NG 1" |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, string> { [1] = "Cell 1 · 보정 대상 2 · 다른 Cell 제외", [2] = "Cell 2 · 보정 대상 1 · NG 1" } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellCsvMenu` · L48–49

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:48–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L48-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | MenuItem[] Program.CellCsvMenu(Drilling.UI.Views.CManualInspectionView) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | MenuItem[] |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | Drilling.UI.Views.CManualInspectionView | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 49 | Invoke | candidate | OverloadResolutionFailure |
| 49 | new RoutedEventArgs | unresolved | None |
| 49 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | ((Button)view.FindName("FilesButton")).ContextMenu!.Items.OfType<MenuItem>().ToArray | unresolved | None |
| 49 | ((Button)view.FindName("FilesButton")).ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 49 | view.FindName | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Files_Click", view, new RoutedEventArgs()) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("FilesButton")).ContextMenu!.Items.OfType<MenuItem>().ToArray() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("FilesButton")).ContextMenu!.Items.OfType<MenuItem>() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 49 | return | 호출자에게 값 또는 제어를 반환합니다: return ((Button)view.FindName("FilesButton")).ContextMenu!.Items.OfType<MenuItem>().ToArray(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunCellCsvMenuCases` · L51–80

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:51–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L51-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunCellCsvMenuCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 55 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | CellCsvState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 56 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 56 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | CellCsvMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | items.Count | resolved | int System.Collections.Generic.IEnumerable<MenuItem>.Count<MenuItem>(System.Func<MenuItem, bool>) |
| 60 | item.Header.ToString()!.Contains | unresolved | None |
| 60 | item.Header.ToString | unresolved | None |
| 60 | items.Count | resolved | int System.Collections.Generic.IEnumerable<MenuItem>.Count<MenuItem>(System.Func<MenuItem, bool>) |
| 60 | item.Header.ToString()!.Contains | unresolved | None |
| 60 | item.Header.ToString | unresolved | None |
| 60 | item.Header.ToString()!.Contains | unresolved | None |
| 60 | item.Header.ToString | unresolved | None |
| 61 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | items.All | resolved | bool System.Collections.Generic.IEnumerable<MenuItem>.All<MenuItem>(System.Func<MenuItem, bool>) |
| 61 | item.Header.ToString()!.Contains | unresolved | None |
| 61 | item.Header.ToString | unresolved | None |
| 61 | item.Header.ToString()!.Contains | unresolved | None |
| 61 | item.Header.ToString | unresolved | None |
| 61 | item.Header.ToString()!.Contains | unresolved | None |
| 61 | item.Header.ToString | unresolved | None |
| 61 | item.Header.ToString()!.Contains | unresolved | None |
| 61 | item.Header.ToString | unresolved | None |
| 61 | item.Header.ToString()!.Contains | unresolved | None |
| 61 | item.Header.ToString | unresolved | None |
| 62 | Render | candidate | OverloadResolutionFailure |
| 62 | view.FindName | unresolved | None |
| 62 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 63 | items.Single | resolved | MenuItem System.Collections.Generic.IEnumerable<MenuItem>.Single<MenuItem>(System.Func<MenuItem, bool>) |
| 63 | item.Header.ToString()!.Contains | unresolved | None |
| 63 | item.Header.ToString | unresolved | None |
| 63 | item.Header.ToString()!.Contains | unresolved | None |
| 63 | item.Header.ToString | unresolved | None |
| 63 | export.RaiseEvent | unresolved | None |
| 63 | new RoutedEventArgs | unresolved | None |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | view.FindName | unresolved | None |
| 67 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | CellCsvMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | items.Single(item => item.Header.ToString()!.Contains("가져오기")).RaiseEvent | unresolved | None |
| 67 | items.Single | resolved | MenuItem System.Collections.Generic.IEnumerable<MenuItem>.Single<MenuItem>(System.Func<MenuItem, bool>) |
| 67 | item.Header.ToString()!.Contains | unresolved | None |
| 67 | item.Header.ToString | unresolved | None |
| 67 | new RoutedEventArgs | unresolved | None |
| 67 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | view.FindName | unresolved | None |
| 70 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 70 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | CellCsvMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | items.All | resolved | bool System.Collections.Generic.IEnumerable<MenuItem>.All<MenuItem>(System.Func<MenuItem, bool>) |
| 72 | Render | candidate | OverloadResolutionFailure |
| 72 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 72 | Render | candidate | OverloadResolutionFailure |
| 72 | view.FindName | unresolved | None |
| 72 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 72 | view.FindName | unresolved | None |
| 73 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 73 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | CellCsvMenu | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Test | candidate | OverloadResolutionFailure |
| 74 | items.Single | resolved | MenuItem System.Collections.Generic.IEnumerable<MenuItem>.Single<MenuItem>(System.Func<MenuItem, bool>) |
| 74 | item.Header.ToString()!.Contains | unresolved | None |
| 74 | item.Header.ToString | unresolved | None |
| 74 | items.Single | resolved | MenuItem System.Collections.Generic.IEnumerable<MenuItem>.Single<MenuItem>(System.Func<MenuItem, bool>) |
| 74 | item.Header.ToString()!.Contains | unresolved | None |
| 74 | item.Header.ToString | unresolved | None |
| 74 | item.Header.ToString()!.Contains | unresolved | None |
| 74 | item.Header.ToString | unresolved | None |
| 75 | view.FindName | unresolved | None |
| 76 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 78 | window.Close | unresolved | None |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[] { "Dark", "Light" }) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvState() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 55 | local-declaration | 지역 변수를 선언합니다: var state = CellCsvState(); |
| 55 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(state); |
| 55 | local-declaration | 지역 변수를 선언합니다: var confirmations = 0; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: state = CellCsvState() |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(state) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: confirmations = 0 |
| 56 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 56 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_, _, _) => { confirmations++; return false; } |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => { confirmations++; return false; } } |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view, 1120, 560) |
| 56 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => { confirmations++; return false; } }; |
| 56 | local-declaration | 지역 변수를 선언합니다: var window = HostRepresentativeView(view, 1120, 560); |
| 56 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => { confirmations++; return false; } } |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: window = HostRepresentativeView(view, 1120, 560) |
| 57 | try | 예외 처리 범위입니다: try |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvMenu(view) |
| 59 | local-declaration | 지역 변수를 선언합니다: var items = CellCsvMenu(view); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: items = CellCsvMenu(view) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_file_menu_exposes_only_integrated_import_and_current_csv_" + theme, items.Length == 2 && items.Count(item => item.Header.ToString()!.Contains("가져오기")) == 1 && items.Count(item => item.Header.ToString()!.Co… |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Count(item => item.Header.ToString()!.Contains("가져오기")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("가져오기") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Count(item => item.Header.ToString()!.Contains("내보내기") && item.Header.ToString()!.Contains("CSV")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("내보내기") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("CSV") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_file_menu_does_not_expose_session_measurement_json_export_or_return_" + theme, items.All(item => !item.Header.ToString()!.Contains("세션") && !item.Header.ToString()!.Contains("최근") && !item.Header.ToString(… |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.All(item => !item.Header.ToString()!.Contains("세션") && !item.Header.ToString()!.Contains("최근") && !item.Header.ToString()!.Contains("작업 Offset 파일 내보내기") && !item.Header.ToString()!.Contains("측정 결과") && !item.Header… |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("세션") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("최근") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("작업 Offset 파일 내보내기") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("측정 결과") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("돌아가기") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(((Button)view.FindName("FilesButton")).ContextMenu!, "cell-csv-popup-active-" + theme.ToLowerInvariant() + ".png") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Single(item => item.Header.ToString()!.Contains("내보내기") && item.Header.ToString()!.Contains("CSV")) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("내보내기") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("CSV") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: export.RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 63 | local-declaration | 지역 변수를 선언합니다: var export = items.Single(item => item.Header.ToString()!.Contains("내보내기") && item.Header.ToString()!.Contains("CSV")); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: export = items.Single(item => item.Header.ToString()!.Contains("내보내기") && item.Header.ToString()!.Contains("CSV")) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_export_delegates_current_saved_csv_picker_without_motion_confirmation_" + theme, fake.Calls.Count == 1 && fake.Calls[0].Action == EN_MANUAL_INSPECTION_UI_ACTION.ExportCurrentOffsetCsv && fake.Calls[0].Requ… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_cancelled_fake_export_does_not_change_working_or_final_state_" + theme, fake.Snapshot == state && fake.Snapshot.FinalOffsetRevisionId == "CSV-BEFORE") |
| 66 | assignment | 값을 대상에 대입합니다: ((Button)view.FindName("FilesButton")).ContextMenu!.IsOpen = false |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 67 | assignment | 값을 대상에 대입합니다: items = CellCsvMenu(view) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvMenu(view) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Single(item => item.Header.ToString()!.Contains("가져오기")).RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Single(item => item.Header.ToString()!.Contains("가져오기")) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("가져오기") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_import_delegates_single_json_or_csv_import_action_" + theme, fake.Calls.Count == 2 && fake.Calls[1].Action == EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle && confirmations == 0) |
| 69 | assignment | 값을 대상에 대입합니다: ((Button)view.FindName("FilesButton")).ContextMenu!.IsOpen = false |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 70 | assignment | 값을 대상에 대입합니다: Version = 701 |
| 70 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending = true |
| 70 | assignment | 값을 대상에 대입합니다: OffsetInitPending = true |
| 70 | assignment | 값을 대상에 대입합니다: items = CellCsvMenu(view) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 701, IsOffsetEditPending = true, OffsetInitPending = true }) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvMenu(view) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_pending_edit_requires_save_before_import_and_csv_export_" + theme, items.All(item => !item.IsEnabled)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.All(item => !item.IsEnabled) |
| 72 | assignment | 값을 대상에 대입합니다: ((Button)view.FindName("FilesButton")).ContextMenu!.IsOpen = false |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "cell-csv-menu-" + theme.ToLowerInvariant() + ".png") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(((Button)view.FindName("FilesButton")).ContextMenu!, "cell-csv-popup-" + theme.ToLowerInvariant() + ".png") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 73 | assignment | 값을 대상에 대입합니다: Version = 702 |
| 73 | assignment | 값을 대상에 대입합니다: HasIncomplete = true |
| 73 | assignment | 값을 대상에 대입합니다: RemainingCount = 1 |
| 73 | assignment | 값을 대상에 대입합니다: items = CellCsvMenu(view) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 702, HasIncomplete = true, RemainingCount = 1 }) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvMenu(view) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_incomplete_measurement_blocks_import_only_" + theme, !items.Single(item => item.Header.ToString()!.Contains("가져오기")).IsEnabled && items.Single(item => item.Header.ToString()!.Contains("내보내기") && item.Heade… |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Single(item => item.Header.ToString()!.Contains("가져오기")) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("가져오기") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Single(item => item.Header.ToString()!.Contains("내보내기") && item.Header.ToString()!.Contains("CSV")) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("내보내기") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("CSV") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 75 | assignment | 값을 대상에 대입합니다: ((Button)view.FindName("FilesButton")).ContextMenu!.IsOpen = false |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { theme, menuCount = items.Length, fakeCalls = fake.Calls.Count, confirmations }) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 78 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCellCsvMenuCases"]
 N0["L53 foreach"]
 M -->|포함| N0
 N1["L57 try"]
 N0 -->|포함| N1
 N2["L78 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunCellScopedBulkCases` · L82–112

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:82–112](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L82-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunCellScopedBulkCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 84 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | CellCsvState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 84 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 84 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 90 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Bulk | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | fake.Calls[0].Request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 92 | fake.Calls.Clear | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Clear() |
| 93 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | ((Task)Invoke(view, "Execute", EN_MANUAL_INSPECTION_UI_ACTION.BulkApply, new CManualInspectionUiRequest { ExpectedVersion = 700, Keys = [state.Points[0].Key] })!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 94 | ((Task)Invoke(view, "Execute", EN_MANUAL_INSPECTION_UI_ACTION.BulkApply, new CManualInspectionUiRequest { ExpectedVersion = 700, Keys = [state.Points[0].Key] })!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 94 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 94 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 97 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Bulk | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | description.Contains | resolved | bool string.Contains(string) |
| 99 | description.Contains | resolved | bool string.Contains(string) |
| 99 | description.Contains | resolved | bool string.Contains(string) |
| 100 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | description.Contains | resolved | bool string.Contains(string) |
| 100 | fake.Calls[0].Request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 100 | ((TextBlock)view.FindName("BulkSummaryText")).Text.Contains | unresolved | None |
| 100 | view.FindName | unresolved | None |
| 101 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Bulk | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 103 | new Dictionary<int, int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 103 | new Dictionary<int, string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 104 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Bulk | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 106 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 107 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Bulk | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 111 | window.Close | unresolved | None |
| 111 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 84 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvState() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake } |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 84 | local-declaration | 지역 변수를 선언합니다: var state = CellCsvState(); |
| 84 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(state); |
| 84 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake }; |
| 84 | local-declaration | 지역 변수를 선언합니다: var window = HostRepresentativeView(view); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: state = CellCsvState() |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(state) |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake } |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: window = HostRepresentativeView(view) |
| 85 | try | 예외 처리 범위입니다: try |
| 87 | local-declaration | 지역 변수를 선언합니다: var confirms = 0; |
| 87 | local-declaration | 지역 변수를 선언합니다: string description = ""; |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: confirms = 0 |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: description = "" |
| 89 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, text, _) => { confirms++; description = text; return true; } |
| 89 | assignment | 값을 대상에 대입합니다: description = text |
| 89 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 0) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([state.Points[0].Key], state.Points[0].Key)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[0].Key], state.Points[0].Key) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bulk() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_overview_uses_explicit_selected_cell_not_whole_model", confirms == 1 && fake.Calls.Count == 1 && fake.Calls[0].Request.CurrentCellNo is null && fake.Calls[0].Request.CellNos.SequenceEqual([state.Points[0].… |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.CellNos.SequenceEqual([state.Points[0].CellNo]) |
| 92 | assignment | 값을 대상에 대입합니다: confirms=0 |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Clear() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 1) |
| 94 | assignment | 값을 대상에 대입합니다: ExpectedVersion = 700 |
| 94 | assignment | 값을 대상에 대입합니다: Keys = [state.Points[0].Key] |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "Execute", EN_MANUAL_INSPECTION_UI_ACTION.BulkApply, new CManualInspectionUiRequest { ExpectedVersion = 700, Keys = [state.Points[0].Key] })!).GetAwaiter().GetResult() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "Execute", EN_MANUAL_INSPECTION_UI_ACTION.BulkApply, new CManualInspectionUiRequest { ExpectedVersion = 700, Keys = [state.Points[0].Key] })!).GetAwaiter() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Execute", EN_MANUAL_INSPECTION_UI_ACTION.BulkApply, new CManualInspectionUiRequest { ExpectedVersion = 700, Keys = [state.Points[0].Key] }) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest { ExpectedVersion = 700, Keys = [state.Points[0].Key] } |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_missing_request_cell_cannot_fall_back_to_open_cell", confirms == 0 && fake.Calls.Count == 0) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 1) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([state.Points[1].Key, state.Points[2].Key], state.Points[2].Key)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[1].Key, state.Points[2].Key], state.Points[2].Key) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view, "HeadFilter", "2") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view, "JudgeFilter", "NG") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bulk() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_bulk_uses_explicit_cell_even_with_other_cell_focus_and_selection", fake.Calls.Count == 1 && fake.Calls[0].Action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply && fake.Calls[0].Request.CurrentCellNo == 1) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_bulk_confirmation_uses_current_cell_count_not_global_count", confirms == 1 && description.Contains("Cell 1") && description.Contains(state.CellBulkSummaryTexts[1]) && !description.Contains(state.BulkSummar… |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains("Cell 1") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains(state.CellBulkSummaryTexts[1]) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains(state.BulkSummaryText) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_visual_filters_do_not_shrink_current_cell_bulk_target", description.Contains("표시한 Cell 전체") && fake.Calls[0].Request.CurrentCellNo == 1 && fake.Calls[0].Request.CellNos.SequenceEqual([1]) && ((TextBlock)vi… |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains("표시한 Cell 전체") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.CellNos.SequenceEqual([1]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("BulkSummaryText")).Text.Contains(state.CellBulkSummaryTexts[1]) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkSummaryText") |
| 101 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => { Invoke(view, "SetMapCellScope", 2); Pump(); return true; } |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 1) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 2) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bulk() |
| 101 | local-declaration | 지역 변수를 선언합니다: var before = fake.Calls.Count; |
| 101 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: before = fake.Calls.Count |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_cell_change_during_modal_is_stale_even_at_same_snapshot_version", fake.Snapshot.Version == 700 && fake.Calls.Count == before) |
| 103 | assignment | 값을 대상에 대입합니다: Version = 703 |
| 103 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts = new Dictionary<int, int> { [1] = 2, [2] = 0 } |
| 103 | assignment | 값을 대상에 대입합니다: [1] = 2 |
| 103 | assignment | 값을 대상에 대입합니다: [2] = 0 |
| 103 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts = new Dictionary<int, string> { [1] = state.CellBulkSummaryTexts[1], [2] = "Cell 2 · 새 OK 0" } |
| 103 | assignment | 값을 대상에 대입합니다: [1] = state.CellBulkSummaryTexts[1] |
| 103 | assignment | 값을 대상에 대입합니다: [2] = "Cell 2 · 새 OK 0" |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 703, CellBulkEligibleCounts = new Dictionary<int, int> { [1] = 2, [2] = 0 }, CellBulkSummaryTexts = new Dictionary<int, string> { [1] = state.CellBulkSummaryTexts[1], [2] = "Cell 2 · 새… |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, int> { [1] = 2, [2] = 0 } |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, string> { [1] = state.CellBulkSummaryTexts[1], [2] = "Cell 2 · 새 OK 0" } |
| 104 | assignment | 값을 대상에 대입합니다: confirms = 0 |
| 104 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => { confirms++; return true; } |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 2) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bulk() |
| 104 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_empty_current_cell_does_not_use_other_cell_global_eligibility", fake.Calls.Count == before && confirms == 0) |
| 106 | assignment | 값을 대상에 대입합니다: Version = 704 |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 704 }) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 1) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 107 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => { fake.Replace(state with { Version = 705 }); Pump(); return true; } |
| 107 | assignment | 값을 대상에 대입합니다: Version = 705 |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with { Version = 705 }) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bulk() |
| 107 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_source_change_during_modal_preserves_scope_and_blocks_dispatch", fake.Calls.Count == before) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { currentCellGuarded = true, globalEligible = state.BulkEligibleCount, cellEligible = state.CellBulkEligibleCounts, fake.Calls.Count }) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 111 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCellScopedBulkCases"]
 N0["L85 try"]
 M -->|포함| N0
 N1["L111 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Bulk` · L88–88

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Bulk() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | ((Button)view.FindName("BulkApplyButton")).RaiseEvent | unresolved | None |
| 88 | view.FindName | unresolved | None |
| 88 | new RoutedEventArgs | unresolved | None |
| 88 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("BulkApplyButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunAbsoluteReferenceUiCases` · L114–135

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:114–135](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L114-L135)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunAbsoluteReferenceUiCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | CellCsvState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 116 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 116 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 120 | Invoke | candidate | OverloadResolutionFailure |
| 120 | new RoutedEventArgs | unresolved | None |
| 121 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 121 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | seen.Contains | resolved | bool string.Contains(string) |
| 125 | seen.Contains | resolved | bool string.Contains(string) |
| 125 | seen.Contains | resolved | bool string.Contains(string) |
| 126 | state.Points.Select(point=>point.Key==target.Key?point with{WorkingXUm=2,WorkingYUm=1,IsProxy=true,ReferenceKey=reference.Key}:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 126 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 127 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 127 | Copy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | fake.Calls[0].Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 129 | Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all").Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 129 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | view.FindName | unresolved | None |
| 130 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | state.Points.Where(point=>point.CellNo==2).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 131 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 131 | saved.Points.Zip(state.Points).All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>.All<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)>(System.Func<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second), bool>) |
| 131 | saved.Points.Zip | resolved | System.Collections.Generic.IEnumerable<(Drilling.UI.Views.CManualInspectionUiPoint First, Drilling.UI.Views.CManualInspectionUiPoint Second)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Zip<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 132 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 134 | window.Close | unresolved | None |
| 134 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 116 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvState() |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake } |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 116 | local-declaration | 지역 변수를 선언합니다: var state = CellCsvState(); |
| 116 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(state); |
| 116 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake }; |
| 116 | local-declaration | 지역 변수를 선언합니다: var window = HostRepresentativeView(view); |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: state = CellCsvState() |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(state) |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake } |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: window = HostRepresentativeView(view) |
| 117 | try | 예외 처리 범위입니다: try |
| 119 | local-declaration | 지역 변수를 선언합니다: var reference = state.Points[0]; |
| 119 | local-declaration | 지역 변수를 선언합니다: var target = state.Points[1]; |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: reference = state.Points[0] |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: target = state.Points[1] |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([reference.Key], reference.Key)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([reference.Key], reference.Key) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetReference_Click", view, new RoutedEventArgs()) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([target.Key], target.Key)) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([target.Key], target.Key) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 122 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, text, _) => { seen = text; return false; } |
| 122 | assignment | 값을 대상에 대입합니다: seen = text |
| 122 | local-declaration | 지역 변수를 선언합니다: var seen = ""; |
| 122 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: seen = "" |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_reference_cancel_never_changes_offset_or_dispatches", fake.Calls.Count == 0 && fake.Snapshot.FinalOffsetPoints[target.Key].XUm == 101) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_reference_confirmation_explains_target_base_plus_copied_error", seen.Contains("기존 Review Offset") && seen.Contains("복사한 편차를 반영") && seen.Contains("최종값도 다릅니다")) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("기존 Review Offset") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("복사한 편차를 반영") |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("최종값도 다릅니다") |
| 126 | assignment | 값을 대상에 대입합니다: Version=706 |
| 126 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select(point=>point.Key==target.Key?point with{WorkingXUm=2,WorkingYUm=1,IsProxy=true,ReferenceKey=reference.Key}:point).ToArray() |
| 126 | assignment | 값을 대상에 대입합니다: WorkingXUm=2 |
| 126 | assignment | 값을 대상에 대입합니다: WorkingYUm=1 |
| 126 | assignment | 값을 대상에 대입합니다: IsProxy=true |
| 126 | assignment | 값을 대상에 대입합니다: ReferenceKey=reference.Key |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point.Key==target.Key?point with{WorkingXUm=2,WorkingYUm=1,IsProxy=true,ReferenceKey=reference.Key}:point).ToArray() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point.Key==target.Key?point with{WorkingXUm=2,WorkingYUm=1,IsProxy=true,ReferenceKey=reference.Key}:point) |
| 126 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key==target.Key?point with{WorkingXUm=2,WorkingYUm=1,IsProxy=true,ReferenceKey=reference.Key}:point |
| 126 | local-declaration | 지역 변수를 선언합니다: var saved = state with {Version=706,Points=state.Points.Select(point=>point.Key==target.Key?point with{WorkingXUm=2,WorkingYUm=1,IsProxy=true,ReferenceKey=reference.Key}:point).ToArray()}; |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: saved = state with {Version=706,Points=state.Points.Select(point=>point.Key==target.Key?point with{WorkingXUm=2,WorkingYUm=1,IsProxy=true,ReferenceKey=reference.Key}:point).ToArray()} |
| 127 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => true |
| 127 | assignment | 값을 대상에 대입합니다: fake.OnExecute = (action, _) => { if (action == EN_MANUAL_INSPECTION_UI_ACTION.CopyReference) fake.Replace(saved); } |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(saved) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Copy() |
| 127 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.CopyReference) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_reference_dispatch_identifies_source_target_and_version", fake.Calls.Count == 1 && fake.Calls[0].Action == EN_MANUAL_INSPECTION_UI_ACTION.CopyReference && fake.Calls[0].Request.ReferenceKey == reference.Ke… |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.Keys.SequenceEqual([target.Key]) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all").Single(point => point.Key == target.Key) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 129 | local-declaration | 지역 변수를 선언합니다: var finalTarget = Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all").Single(point => point.Key == target.Key); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: finalTarget = Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all").Single(point => point.Key == target.Key) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_reference_stage_does_not_add_target_B_or_save_csv",finalTarget.MeasurementXUm==2&&finalTarget.MeasurementYUm==1&&finalTarget.BaseXUm==target.BaseXUm&&saved.FinalOffsetRevisionId==state.FinalOffsetRevisionI… |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_csv_reference_reply_keeps_other_cell_offsets_and_original_measurements",state.Points.Where(point=>point.CellNo==2).All(point=>saved.FinalOffsetPoints[point.Key]==state.FinalOffsetPoints[point.Key])&&saved.Poin… |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(point=>point.CellNo==2).All(point=>saved.FinalOffsetPoints[point.Key]==state.FinalOffsetPoints[point.Key]) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(point=>point.CellNo==2) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Zip(state.Points).All(pair=>pair.First.OriginalXUm==pair.Second.OriginalXUm&&pair.First.OriginalJudge==pair.Second.OriginalJudge) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Points.Zip(state.Points) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { sourceFinalX = reference.ReferenceFinalXUm, targetBeforeX = target.BaseXUm, targetAfterX = finalTarget.BaseXUm }) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 134 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunAbsoluteReferenceUiCases"]
 N0["L117 try"]
 M -->|포함| N0
 N1["L127 if"]
 N0 -->|포함| N1
 N2["L134 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Copy` · L123–123

[tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L123-L123)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Copy() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:153:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 123 | ((Button)view.FindName("CopyReferenceButton")).RaiseEvent | unresolved | None |
| 123 | view.FindName | unresolved | None |
| 123 | new RoutedEventArgs | unresolved | None |
| 123 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("CopyReferenceButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
