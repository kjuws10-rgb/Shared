# tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 80ac12c9078ab4128049fcfd5e9651b8c7bb33ba29f116ab11d6b047a496903b |
| 파일 분류 | code |
| 원본 크기/행 | 17,482 bytes / 168 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/8f2e9912e1edf8217f1f.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–168 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| BulkFinalConsistency | MethodDeclaration | L10–29 | int Program.BulkFinalConsistency() |
| BulkFinalState | MethodDeclaration | L31–49 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.BulkFinalState() |
| BulkFinalVerified | MethodDeclaration | L51–59 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.BulkFinalVerified(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| BulkFinalRaw | MethodDeclaration | L61–61 | string Program.BulkFinalRaw(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| BulkFinalMeasurementMode | MethodDeclaration | L62–66 | void Program.BulkFinalMeasurementMode(Drilling.UI.Views.CManualInspectionView) |
| RunBulkFinalConfirmationCases | MethodDeclaration | L67–101 | void Program.RunBulkFinalConfirmationCases(System.Collections.Generic.List<object>) |
| RunBulkFinalOutcomeCases | MethodDeclaration | L103–145 | void Program.RunBulkFinalOutcomeCases(System.Collections.Generic.List<object>) |
| RunBulkFinalLayoutCases | MethodDeclaration | L147–167 | void Program.RunBulkFinalLayoutCases(System.Collections.Generic.List<object>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `BulkFinalConsistency` · L10–29

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:10–29](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L10-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.BulkFinalConsistency() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 15 | RunBulkFinalConfirmationCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | RunBulkFinalOutcomeCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | RunBulkFinalLayoutCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 20 | new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictionary | candidate | OverloadResolutionFailure |
| 21 | Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 21 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 21 | System.Security.Cryptography.SHA256.HashData | candidate | OverloadResolutionFailure |
| 21 | File.ReadAllBytes | unresolved | None |
| 21 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 22 | File.WriteAllText | unresolved | None |
| 22 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 22 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 26 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 27 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 12 | local-declaration | 지역 변수를 선언합니다: var observations = new List<object>(); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: observations = new List<object>() |
| 13 | try | 예외 처리 범위입니다: try |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkFinalConfirmationCases(observations) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkFinalOutcomeCases(observations) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkFinalLayoutCases(observations) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_unexpected_exception", false, error.ToString()) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 19 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDictionar… |
| 20 | local-declaration | 지역 변수를 선언합니다: var sourceHashes = new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .To |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: sourceHashes = new[] { "Views/CManualInspectionView.xaml", "Views/CManualInspectionView.xaml.cs", "Views/CManualInspectionUiContract.cs", "Views/CManualInspectionMapControl.cs", "Views/CManualInspectionScatterControl.cs" } .ToDict |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))).ToLowerInvariant() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path)))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource, path))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource, path)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource, path) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-bulk-final-consistency-results.json") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-bulk-final-consistency-results.json"), JsonSerializer.Serialize(new { passed = _failures == 0, tests = Checks.Count, failures = _failures, checks = Checks, observations, source… |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { passed = _failures == 0, tests = Checks.Count, failures = _failures, checks = Checks, observations, sourceHashes, scope = "Actual source-linked WPF controls/themes and immutable synthetic s… |
| 26 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Bulk final consistency UI: {Checks.Count - _failures}/{Checks.Count}") |
| 28 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 28 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BulkFinalConsistency"]
 N0["L13 try"]
 M -->|포함| N0
 N1["L19 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkFinalState` · L31–49

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:31–49](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L31-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.BulkFinalState() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 33 | FinalOffsetFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | new Dictionary<string, CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary() |
| 41 | new | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 41 | new | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 42 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 42 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 42 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 44 | new string | resolved | string.String(char, int) |
| 46 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 46 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinalOffsetFixture() |
| 33 | local-declaration | 지역 변수를 선언합니다: var initial = FinalOffsetFixture(); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: initial = FinalOffsetFixture() |
| 34 | assignment | 값을 대상에 대입합니다: WorkingJudge = "OK" |
| 34 | assignment | 값을 대상에 대입합니다: OriginalJudge = "OK" |
| 34 | assignment | 값을 대상에 대입합니다: WorkingXUm = 2 |
| 34 | assignment | 값을 대상에 대입합니다: WorkingYUm = -3 |
| 34 | assignment | 값을 대상에 대입합니다: OriginalXUm = 2 |
| 34 | assignment | 값을 대상에 대입합니다: OriginalYUm = -3 |
| 34 | assignment | 값을 대상에 대입합니다: BaseXUm = 4 |
| 34 | assignment | 값을 대상에 대입합니다: BaseYUm = 6 |
| 34 | local-declaration | 지역 변수를 선언합니다: var first = initial.Points[0] with { WorkingJudge = "OK", OriginalJudge = "OK", WorkingXUm = 2, WorkingYUm = -3, OriginalXUm = 2, OriginalYUm = -3, BaseXUm = 4, BaseYUm = 6, HasAppliedOffset = true, IsMasked = false, IsOperatorRes |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: first = initial.Points[0] with { WorkingJudge = "OK", OriginalJudge = "OK", WorkingXUm = 2, WorkingYUm = -3, OriginalXUm = 2, OriginalYUm = -3, BaseXUm = 4, BaseYUm = 6, HasAppliedOffset = true, IsMasked = false, IsOperatorResult  |
| 35 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 35 | assignment | 값을 대상에 대입합니다: IsMasked = false |
| 35 | assignment | 값을 대상에 대입합니다: IsOperatorResult = false |
| 35 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 35 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 35 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 35 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 35 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm = 2 |
| 35 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm = -3 |
| 35 | assignment | 값을 대상에 대입합니다: CandidateXUm = null |
| 35 | assignment | 값을 대상에 대입합니다: CandidateYUm = null |
| 36 | assignment | 값을 대상에 대입합니다: WorkingJudge = "NG" |
| 36 | assignment | 값을 대상에 대입합니다: OriginalJudge = "NG" |
| 36 | assignment | 값을 대상에 대입합니다: WorkingXUm = 9 |
| 36 | assignment | 값을 대상에 대입합니다: WorkingYUm = 9 |
| 36 | assignment | 값을 대상에 대입합니다: OriginalXUm = 9 |
| 36 | assignment | 값을 대상에 대입합니다: OriginalYUm = 9 |
| 36 | assignment | 값을 대상에 대입합니다: BaseXUm = 8 |
| 36 | assignment | 값을 대상에 대입합니다: BaseYUm = -4 |
| 36 | local-declaration | 지역 변수를 선언합니다: var second = initial.Points[1] with { WorkingJudge = "NG", OriginalJudge = "NG", WorkingXUm = 9, WorkingYUm = 9, OriginalXUm = 9, OriginalYUm = 9, BaseXUm = 8, BaseYUm = -4, HasAppliedOffset = true, IsMasked = false, IsOperatorRes |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: second = initial.Points[1] with { WorkingJudge = "NG", OriginalJudge = "NG", WorkingXUm = 9, WorkingYUm = 9, OriginalXUm = 9, OriginalYUm = 9, BaseXUm = 8, BaseYUm = -4, HasAppliedOffset = true, IsMasked = false, IsOperatorResult  |
| 37 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = true |
| 37 | assignment | 값을 대상에 대입합니다: IsMasked = false |
| 37 | assignment | 값을 대상에 대입합니다: IsOperatorResult = false |
| 37 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 37 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized = false |
| 37 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared = false |
| 37 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 37 | assignment | 값을 대상에 대입합니다: CandidateXUm = null |
| 37 | assignment | 값을 대상에 대입합니다: CandidateYUm = null |
| 38 | return | 호출자에게 값 또는 제어를 반환합니다: return initial with { Version = 600, RecipeId = "UI_BULK_MODEL", RunId = "UI_BULK_RUN", Points = [first, second], ActiveRevisionId = "B-BEFORE", CandidateRows = [], CandidateStatus = "후보 없음", HasFinalOffsetSnapshot = true, FinalOf |
| 40 | assignment | 값을 대상에 대입합니다: Version = 600 |
| 40 | assignment | 값을 대상에 대입합니다: RecipeId = "UI_BULK_MODEL" |
| 40 | assignment | 값을 대상에 대입합니다: RunId = "UI_BULK_RUN" |
| 40 | assignment | 값을 대상에 대입합니다: Points = [first, second] |
| 40 | assignment | 값을 대상에 대입합니다: ActiveRevisionId = "B-BEFORE" |
| 40 | assignment | 값을 대상에 대입합니다: CandidateRows = [] |
| 40 | assignment | 값을 대상에 대입합니다: CandidateStatus = "후보 없음" |
| 41 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot = true |
| 41 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints = new Dictionary<string, CManualInspectionUiOffset> { [first.Key] = new(4, 6), [second.Key] = new(8, -4) } |
| 41 | assignment | 값을 대상에 대입합니다: [first.Key] = new(4, 6) |
| 41 | assignment | 값을 대상에 대입합니다: [second.Key] = new(8, -4) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionUiOffset> { [first.Key] = new(4, 6), [second.Key] = new(8, -4) } |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(4, 6) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(8, -4) |
| 42 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys = new HashSet<string>([first.Key, second.Key], StringComparer.Ordinal) |
| 42 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys = new HashSet<string>() |
| 42 | assignment | 값을 대상에 대입합니다: FinalInitializedOffsetKeys = new HashSet<string>() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>([first.Key, second.Key], StringComparer.Ordinal) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 43 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId = "SAVED-BEFORE" |
| 43 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName = "20261124_before_reviewoffset.csv" |
| 43 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath = @"C:\SyntheticOnly\Config\RECIPE\UI_BULK_MODEL_reviewoffset\20261124_before_reviewoffset.csv" |
| 44 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256 = new string('a', 64) |
| 44 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount = 2 |
| 44 | assignment | 값을 대상에 대입합니다: FinalOffsetInitializedRowCount = 0 |
| 44 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode = "NONE" |
| 44 | assignment | 값을 대상에 대입합니다: LastSaveVerificationText = "" |
| 44 | assignment | 값을 대상에 대입합니다: LastSavedRevisionId = "" |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('a', 64) |
| 45 | assignment | 값을 대상에 대입합니다: CanBulkApply = true |
| 45 | assignment | 값을 대상에 대입합니다: BulkEligibleCount = 1 |
| 45 | assignment | 값을 대상에 대입합니다: BulkSummaryText = "모델 전체 · 보정 대상 1 · NG 1" |
| 45 | assignment | 값을 대상에 대입합니다: DeltaLimitUm = 31 |
| 45 | assignment | 값을 대상에 대입합니다: TotalLimitUm = 402 |
| 46 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts = new Dictionary<int,int>{{1,1}} |
| 46 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts = new Dictionary<int,string>{{1,"Cell 1 · 보정 대상 1 · NG 1"}} |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>{{1,1}} |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>{{1,"Cell 1 · 보정 대상 1 · NG 1"}} |
| 47 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending = false |
| 47 | assignment | 값을 대상에 대입합니다: OffsetInitPending = false |
| 47 | assignment | 값을 대상에 대입합니다: IsBusy = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkFinalVerified` · L51–59

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:51–59](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L51-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.BulkFinalVerified(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| before | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 53 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 53 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 54 | before.Points.Select((point, i) => i == 0 ? point with { BaseXUm = 2, BaseYUm = -3 } : point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 54 | before.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 55 | new Dictionary<string, CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.UI.Views.CManualInspectionUiOffset>>) |
| 55 | new | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 58 | new string | resolved | string.String(char, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | assignment | 값을 대상에 대입합니다: Version = before.Version + 1 |
| 53 | assignment | 값을 대상에 대입합니다: ActiveRevisionId = "B-AFTER" |
| 53 | assignment | 값을 대상에 대입합니다: CanBulkApply = false |
| 53 | assignment | 값을 대상에 대입합니다: BulkEligibleCount = 0 |
| 53 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts = new Dictionary<int,int>() |
| 53 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts = new Dictionary<int,string>() |
| 53 | assignment | 값을 대상에 대입합니다: CandidateStatus = "APPLIED" |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>() |
| 54 | assignment | 값을 대상에 대입합니다: Points = before.Points.Select((point, i) => i == 0 ? point with { BaseXUm = 2, BaseYUm = -3 } : point).ToArray() |
| 54 | assignment | 값을 대상에 대입합니다: BaseXUm = 2 |
| 54 | assignment | 값을 대상에 대입합니다: BaseYUm = -3 |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Points.Select((point, i) => i == 0 ? point with { BaseXUm = 2, BaseYUm = -3 } : point).ToArray() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Points.Select((point, i) => i == 0 ? point with { BaseXUm = 2, BaseYUm = -3 } : point) |
| 54 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 0 ? point with { BaseXUm = 2, BaseYUm = -3 } : point |
| 55 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints = new Dictionary<string, CManualInspectionUiOffset>(before.FinalOffsetPoints) { [before.Points[0].Key] = new(2, -3) } |
| 55 | assignment | 값을 대상에 대입합니다: [before.Points[0].Key] = new(2, -3) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, CManualInspectionUiOffset>(before.FinalOffsetPoints) { [before.Points[0].Key] = new(2, -3) } |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2, -3) |
| 56 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId = "SAVED-AFTER" |
| 56 | assignment | 값을 대상에 대입합니다: LastSavedRevisionId = "SAVED-AFTER" |
| 56 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode = "VERIFIED" |
| 57 | assignment | 값을 대상에 대입합니다: LastSaveVerificationText = "저장·CSV 확인 완료" |
| 57 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText = "저장된 최종 Review 보정 · DESIGN µm" |
| 58 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName = "20261124_after_reviewoffset.csv" |
| 58 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath = @"C:\SyntheticOnly\Config\RECIPE\UI_BULK_MODEL_reviewoffset\20261124_after_reviewoffset.csv" |
| 58 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256 = new string('b', 64) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('b', 64) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkFinalRaw` · L61–61

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.BulkFinalRaw(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 61 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IEnumerable<<anonymous type: string Key, string WorkingJudge, double? WorkingXUm, double? WorkingYUm, string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>>(System.Collections.Generic.IEnumerable<<anonymous type: string Key, string WorkingJudge, double? WorkingXUm, double? WorkingYUm, string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>, System.Text.Json.JsonSerializerOptions?) |
| 61 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string Key, string WorkingJudge, double? WorkingXUm, double? WorkingYUm, string OriginalJudge, double? OriginalXUm, double? OriginalYUm>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, <anonymous type: string Key, string WorkingJudge, double? WorkingXUm, double? WorkingYUm, string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, <anonymous type: string Key, string WorkingJudge, double? WorkingXUm, double? WorkingYUm, string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points.Select(point => new { point.Key, point.WorkingJudge, point.WorkingXUm, point.WorkingYUm, point.OriginalJudge, point.OriginalXUm, point.OriginalYUm })) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point => new { point.Key, point.WorkingJudge, point.WorkingXUm, point.WorkingYUm, point.OriginalJudge, point.OriginalXUm, point.OriginalYUm }) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BulkFinalMeasurementMode` · L62–66

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:62–66](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L62-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.BulkFinalMeasurementMode(Drilling.UI.Views.CManualInspectionView) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | Drilling.UI.Views.CManualInspectionView | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view, "ScatterDataCombo", "WORKING") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBulkFinalConfirmationCases` · L67–101

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:67–101](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L67-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunBulkFinalConfirmationCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 69 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | BulkFinalState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 69 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 69 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | BulkFinalMeasurementMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | ((Button)view.FindName("BulkApplyButton")).RaiseEvent | unresolved | None |
| 75 | view.FindName | unresolved | None |
| 75 | new RoutedEventArgs | unresolved | None |
| 75 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | view.FindName | unresolved | None |
| 77 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | seen.Contains | resolved | bool string.Contains(string) |
| 77 | seen.Contains | resolved | bool string.Contains(string) |
| 77 | seen.Contains | resolved | bool string.Contains(string) |
| 77 | seen.Contains | resolved | bool string.Contains(string) |
| 78 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | seen.Contains | resolved | bool string.Contains(string) |
| 78 | seen.Contains | resolved | bool string.Contains(string) |
| 78 | seen.Contains | resolved | bool string.Contains(string) |
| 79 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | seen.Contains | resolved | bool string.Contains(string) |
| 79 | seen.Contains | resolved | bool string.Contains(string) |
| 79 | seen.Contains | resolved | bool string.Contains(string) |
| 79 | seen.Contains | resolved | bool string.Contains(string) |
| 79 | seen.Contains | resolved | bool string.Contains(string) |
| 80 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | seen.Contains | resolved | bool string.Contains(string) |
| 80 | seen.Contains | resolved | bool string.Contains(string) |
| 80 | seen.Contains | resolved | bool string.Contains(string) |
| 81 | BulkFinalRaw | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | BulkFinalVerified | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 84 | ((Button)view.FindName("BulkApplyButton")).RaiseEvent | unresolved | None |
| 84 | view.FindName | unresolved | None |
| 84 | new RoutedEventArgs | unresolved | None |
| 84 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | view.FindName | unresolved | None |
| 87 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | view.FindName | unresolved | None |
| 89 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | projected.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 89 | projected.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 90 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Select(row => (CManualInspectionUiPoint)row.GetType().GetProperty("Point")!.GetValue(row)!).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 91 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<object>.Select<object, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<object, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 91 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 91 | view.FindName | unresolved | None |
| 91 | row.GetType().GetProperty("Point")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 91 | row.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 91 | row.GetType | resolved | System.Type object.GetType() |
| 92 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | rows.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 92 | rows.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 93 | view.FindName | unresolved | None |
| 94 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | view.FindName | unresolved | None |
| 95 | ((TextBlock)view.FindName("FinalOffsetInfoText")).Text.Contains | unresolved | None |
| 95 | view.FindName | unresolved | None |
| 96 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | ((TextBlock)view.FindName("ColorDescriptionText")).ToolTip.ToString()!.Contains | unresolved | None |
| 96 | ((TextBlock)view.FindName("ColorDescriptionText")).ToolTip.ToString | unresolved | None |
| 96 | view.FindName | unresolved | None |
| 97 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | BulkFinalRaw | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 100 | window.Close | unresolved | None |
| 100 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalState() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake } |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 69 | local-declaration | 지역 변수를 선언합니다: var state = BulkFinalState(); |
| 69 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(state); |
| 69 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake }; |
| 69 | local-declaration | 지역 변수를 선언합니다: var window = HostRepresentativeView(view); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: state = BulkFinalState() |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(state) |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake } |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: window = HostRepresentativeView(view) |
| 70 | try | 예외 처리 범위입니다: try |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalMeasurementMode(view) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view, "JudgeFilter", "NG") |
| 73 | local-declaration | 지역 변수를 선언합니다: string seen = ""; |
| 73 | local-declaration | 지역 변수를 선언합니다: var confirms = 0; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: seen = "" |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: confirms = 0 |
| 74 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (title, text, button) => { confirms++; seen = title + "\n" + text + "\n" + button; return false; } |
| 74 | assignment | 값을 대상에 대입합니다: seen = title + "\n" + text + "\n" + button |
| 74 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("BulkApplyButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_cancel_preserves_user_mode_and_does_not_dispatch", confirms == 1 && fake.Calls.Count == 0 && MeasurementMapMode(view) == "level" && !(((CManualInspectionScatterControl)view.FindName("ScatterPlot")).DataK… |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_confirmation_identifies_actual_model_and_current_cell_scope", seen.Contains(state.RecipeId) && seen.Contains("Cell 1") && seen.Contains("표시한 Cell 전체") && seen.Contains("다른 Cell")) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains(state.RecipeId) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("Cell 1") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("표시한 Cell 전체") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("다른 Cell") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_confirmation_explains_target_base_plus_measured_or_copied_error",seen.Contains("F = B + Δ")&&seen.Contains("실측·대표 복사")&&seen.Contains("편차 Δ")) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("F = B + Δ") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("실측·대표 복사") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("편차 Δ") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_confirmation_lists_numeric_limits_and_storage_readback", seen.Contains("31") && seen.Contains("402") && seen.Contains("µm") && seen.Contains("CSV") && seen.Contains("다시 읽")) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("31") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("402") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("µm") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("CSV") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("다시 읽") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_confirmation_retains_ng_unmeasured_and_protected_offsets", seen.Contains("NG") && seen.Contains("미측정") && seen.Contains("보호 Offset")) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("NG") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("미측정") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: seen.Contains("보호 Offset") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalRaw(state) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalVerified(state) |
| 81 | local-declaration | 지역 변수를 선언합니다: var rawBefore = BulkFinalRaw(state); |
| 81 | local-declaration | 지역 변수를 선언합니다: var verified = BulkFinalVerified(state); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: rawBefore = BulkFinalRaw(state) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: verified = BulkFinalVerified(state) |
| 82 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting = (_, _, _) => true |
| 83 | assignment | 값을 대상에 대입합니다: fake.OnExecute = (action, _) => { if (action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) fake.Replace(verified); } |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(verified) |
| 83 | if | 조건에 따라 분기합니다: if (action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("BulkApplyButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_accepted_request_uses_frozen_version_and_cell_without_motion", fake.Calls.Count == 1 && fake.Calls[0].Action == EN_MANUAL_INSPECTION_UI_ACTION.BulkApply && fake.Calls[0].Request.ExpectedVersion == 600 &&… |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_verified_csv_does_not_replace_measurement_display_mode",MeasurementMapMode(view)=="level"&&!Field<bool>(view,"_scatterOriginal")&&((CManualInspectionScatterControl)view.FindName("ScatterPlot")).DataKind=… |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_scatterOriginal") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_cell_apply_does_not_drop_user_ng_filter", Field<string>(view, "_judge") == "NG") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view, "_judge") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 88 | local-declaration | 지역 변수를 선언합니다: var projected = Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all"); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: projected = Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"), "_all") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_map_keeps_current_delta_not_old_B",projected.Single(point=>point.Key==state.Points[0].Key).WorkingXUm==2&&projected.Single(point=>point.Key==state.Points[0].Key).WorkingYUm==-3) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projected.Single(point=>point.Key==state.Points[0].Key) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projected.Single(point=>point.Key==state.Points[0].Key) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view, "JudgeFilter", "ALL") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Select(row => (CManualInspectionUiPoint)row.GetType().GetProperty("Point")!.GetValue(row)!).ToArray() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Select(row => (CManualInspectionUiPoint)row.GetType().GetProperty("Point")!.GetValue(row)!) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.GetType().GetProperty("Point")!.GetValue(row) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.GetType().GetProperty("Point") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.GetType() |
| 91 | local-declaration | 지역 변수를 선언합니다: var rows = ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Select(row => (CManualInspectionUiPoint)row.GetType().GetProperty("Point")!.GetValue(row)!).ToArray(); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: rows = ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Select(row => (CManualInspectionUiPoint)row.GetType().GetProperty("Point")!.GetValue(row)!).ToArray() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_table_keeps_measurement_delta",rows.Single(point=>point.Key==state.Points[0].Key).MeasurementXUm==2&&rows.Single(point=>point.Key==state.Points[0].Key).MeasurementYUm==-3) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Single(point=>point.Key==state.Points[0].Key) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Single(point=>point.Key==state.Points[0].Key) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 93 | local-declaration | 지역 변수를 선언합니다: var plot = (CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: plot = (CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_scatter_uses_current_measurement_population_including_NG",plot.DataKind=="WORKING"&&plot.Metrics.Count==2&&plot.Metrics.MeanX==5.5&&plot.Metrics.MeanY==3) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_verified_file_and_readback_status_are_current", ((TextBlock)view.FindName("FinalOffsetFileText")).Text == verified.FinalOffsetFileName && ((TextBlock)view.FindName("FinalOffsetInfoText")).Text.Contains(v… |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalOffsetFileText") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalOffsetInfoText")).Text.Contains(verified.LastSaveVerificationText) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalOffsetInfoText") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_map_explains_measured_and_copied_error_accumulation",((TextBlock)view.FindName("ColorDescriptionText")).ToolTip.ToString()!.Contains("기존 Review Offset에 이번 편차를 반영")) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("ColorDescriptionText")).ToolTip.ToString()!.Contains("기존 Review Offset에 이번 편차를 반영") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("ColorDescriptionText")).ToolTip.ToString() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ColorDescriptionText") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_apply_changes_display_basis_without_rewriting_raw_measurement", BulkFinalRaw(fake.Snapshot) == rawBefore && state.Points[0].BaseXUm == 4 && state.FinalOffsetPoints[state.Points[0].Key].XUm == 4) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalRaw(fake.Snapshot) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { verifiedModel = fake.Snapshot.RecipeId, fake.Snapshot.LastSaveVerificationCode, fake.Snapshot.LastSavedRevisionId, plot.Metrics.MeanX, plot.Metrics.MeanY }) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 100 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkFinalConfirmationCases"]
 N0["L70 try"]
 M -->|포함| N0
 N1["L83 if"]
 N0 -->|포함| N1
 N2["L100 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBulkFinalOutcomeCases` · L103–145

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:103–145](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L103-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunBulkFinalOutcomeCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 107 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | BulkFinalState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | BulkFinalVerified | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 108 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 110 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 110 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 110 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | BulkFinalMeasurementMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | BulkFinalVerified | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 128 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 130 | ((Task)Invoke(view, "Execute", action, new CManualInspectionUiRequest { ExpectedVersion = state.Version, Keys = [state.Points[0].Key], CurrentCellNo = 1, CellNos = [1] })!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 130 | ((Task)Invoke(view, "Execute", action, new CManualInspectionUiRequest { ExpectedVersion = state.Version, Keys = [state.Points[0].Key], CurrentCellNo = 1, CellNos = [1] })!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 130 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 130 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | view.FindName | unresolved | None |
| 131 | view.FindName | unresolved | None |
| 131 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | view.FindName | unresolved | None |
| 136 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | info.Contains | unresolved | None |
| 136 | info.Contains | unresolved | None |
| 138 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 138 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | view.FindName | unresolved | None |
| 140 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 141 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | window.Close | unresolved | None |
| 143 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 105 | foreach | 컬렉션 요소를 순회합니다: foreach (var outcome in new[] { "PENDING", "UNSUPPORTED", "READ_FAILED", "SUPERSEDED", "MISMATCH", "NOT_APPLIED", "NOOP_PRIOR_VERIFIED", "SAME_SAVE", "WRONG_REVISION", "NO_FINAL", "THROW", "FORCE" }) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalState() |
| 107 | local-declaration | 지역 변수를 선언합니다: var state = BulkFinalState(); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: state = BulkFinalState() |
| 108 | assignment | 값을 대상에 대입합니다: state = BulkFinalVerified(state) with { Version = 600, CanBulkApply = true, BulkEligibleCount = 1, CellBulkEligibleCounts = new Dictionary<int,int>{{1,1}}, CellBulkSummaryTexts = new Dictionary<int,string>{{1,"Cell 1 · 보정 대상 1"}}  |
| 108 | assignment | 값을 대상에 대입합니다: Version = 600 |
| 108 | assignment | 값을 대상에 대입합니다: CanBulkApply = true |
| 108 | assignment | 값을 대상에 대입합니다: BulkEligibleCount = 1 |
| 108 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts = new Dictionary<int,int>{{1,1}} |
| 108 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts = new Dictionary<int,string>{{1,"Cell 1 · 보정 대상 1"}} |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalVerified(state) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>{{1,1}} |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>{{1,"Cell 1 · 보정 대상 1"}} |
| 108 | if | 조건에 따라 분기합니다: if (outcome == "SAME_SAVE") |
| 109 | assignment | 값을 대상에 대입합니다: state = state with { LastSavedRevisionId = "SAVED-BEFORE", LastSaveVerificationCode = "VERIFIED" } |
| 109 | assignment | 값을 대상에 대입합니다: LastSavedRevisionId = "SAVED-BEFORE" |
| 109 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode = "VERIFIED" |
| 109 | if | 조건에 따라 분기합니다: if (outcome == "NOOP_PRIOR_VERIFIED") |
| 110 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 110 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_, _, _) => true |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => true } |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 110 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(state); |
| 110 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => true }; |
| 110 | local-declaration | 지역 변수를 선언합니다: var window = HostRepresentativeView(view); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(state) |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_, _, _) => true } |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: window = HostRepresentativeView(view) |
| 111 | try | 예외 처리 범위입니다: try |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalMeasurementMode(view) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalVerified(state) |
| 113 | local-declaration | 지역 변수를 선언합니다: var verified = BulkFinalVerified(state); |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: verified = BulkFinalVerified(state) |
| 114 | local-declaration | 지역 변수를 선언합니다: var reply = outcome switch { "PENDING" or "UNSUPPORTED" or "READ_FAILED" or "SUPERSEDED" or "MISMATCH" => verified with { HasFinalOffsetSnapshot = false, LastSaveVerificationCode = outcome, LastSaveVerificationText = outcome switc |
| 114 | switch-expression | 값별 결과식을 선택합니다: outcome switch { "PENDING" or "UNSUPPORTED" or "READ_FAILED" or "SUPERSEDED" or "MISMATCH" => verified with { HasFinalOffsetSnapshot = false, LastSaveVerificationCode = outcome, LastSaveVerificationText = outcome switch { "PENDING |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: reply = outcome switch { "PENDING" or "UNSUPPORTED" or "READ_FAILED" or "SUPERSEDED" or "MISMATCH" => verified with { HasFinalOffsetSnapshot = false, LastSaveVerificationCode = outcome, LastSaveVerificationText = outcome switch {  |
| 118 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot = false |
| 118 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode = outcome |
| 119 | assignment | 값을 대상에 대입합니다: LastSaveVerificationText = outcome switch { "PENDING" => "CSV 저장됨 · 재확인 중", "UNSUPPORTED" => "CSV 저장됨 · 조회 미지원", "SUPERSEDED" => "CSV 저장됨 · 최신값 변경", "MISMATCH" => "CSV 저장됨 · 내용 불일치", _ => "CSV 저장됨 · 재확인 실패" } |
| 119 | switch-expression | 값별 결과식을 선택합니다: outcome switch { "PENDING" => "CSV 저장됨 · 재확인 중", "UNSUPPORTED" => "CSV 저장됨 · 조회 미지원", "SUPERSEDED" => "CSV 저장됨 · 최신값 변경", "MISMATCH" => "CSV 저장됨 · 내용 불일치", _ => "CSV 저장됨 · 재확인 실패" } |
| 120 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText = "최종 저장값 확인 실패 · 재확인 필요" |
| 122 | assignment | 값을 대상에 대입합니다: Version = 601 |
| 122 | assignment | 값을 대상에 대입합니다: LastSaveVerificationCode = "NONE" |
| 122 | assignment | 값을 대상에 대입합니다: LastSaveVerificationText = "새로운 적용 결과 없음" |
| 123 | assignment | 값을 대상에 대입합니다: Version = 601 |
| 124 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId = "OTHER-EXTERNAL-REVISION" |
| 125 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot = false |
| 128 | assignment | 값을 대상에 대입합니다: fake.OnExecute = (_, _) => { if (outcome == "THROW") throw new InvalidOperationException("synthetic CSV operation rejected before save"); fake.Replace(reply); } |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("synthetic CSV operation rejected before save") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(reply) |
| 128 | if | 조건에 따라 분기합니다: if (outcome == "THROW") |
| 128 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("synthetic CSV operation rejected before save"); |
| 129 | conditional-expression | 조건에 따라 결과식을 선택합니다: outcome == "FORCE" ? EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement : EN_MANUAL_INSPECTION_UI_ACTION.BulkApply |
| 129 | local-declaration | 지역 변수를 선언합니다: var action = outcome == "FORCE" ? EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement : EN_MANUAL_INSPECTION_UI_ACTION.BulkApply; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: action = outcome == "FORCE" ? EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement : EN_MANUAL_INSPECTION_UI_ACTION.BulkApply |
| 130 | assignment | 값을 대상에 대입합니다: ExpectedVersion = state.Version |
| 130 | assignment | 값을 대상에 대입합니다: Keys = [state.Points[0].Key] |
| 130 | assignment | 값을 대상에 대입합니다: CurrentCellNo = 1 |
| 130 | assignment | 값을 대상에 대입합니다: CellNos = [1] |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "Execute", action, new CManualInspectionUiRequest { ExpectedVersion = state.Version, Keys = [state.Points[0].Key], CurrentCellNo = 1, CellNos = [1] })!).GetAwaiter().GetResult() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "Execute", action, new CManualInspectionUiRequest { ExpectedVersion = state.Version, Keys = [state.Points[0].Key], CurrentCellNo = 1, CellNos = [1] })!).GetAwaiter() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Execute", action, new CManualInspectionUiRequest { ExpectedVersion = state.Version, Keys = [state.Points[0].Key], CurrentCellNo = 1, CellNos = [1] }) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest { ExpectedVersion = state.Version, Keys = [state.Points[0].Key], CurrentCellNo = 1, CellNos = [1] } |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_does_not_switch_without_this_verified_save_" + outcome, MeasurementMapMode(view) == "level" && !(((CManualInspectionScatterControl)view.FindName("ScatterPlot")).DataKind=="OFFSETS") && !(((CManualInspect… |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view, "_scatterOriginal") |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_outcome_dispatches_only_requested_non_motion_action_" + outcome, fake.Calls.Count == 1 && fake.Calls[0].Action == action) |
| 133 | if | 조건에 따라 분기합니다: if (outcome == "READ_FAILED") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalOffsetInfoText") |
| 135 | local-declaration | 지역 변수를 선언합니다: var info = ((TextBlock)view.FindName("FinalOffsetInfoText")).Text; |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: info = ((TextBlock)view.FindName("FinalOffsetInfoText")).Text |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_unverified_distinguishes_committed_csv_from_readback_failure", info.Contains("CSV 저장됨") && info.Contains("재확인 실패")) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Contains("CSV 저장됨") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Contains("재확인 실패") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_failed_readback_keeps_measurement_values",MeasurementMapMode(view)=="level"&&Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All(point=>po… |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All(point=>point.MeasurementXUm==point.WorkingXUm) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_operation_failure_unlocks_confirmation_and_preserves_old_csv", !Field<bool>(view, "_actionConfirmationPending") && fake.Snapshot.FinalOffsetRevisionId == state.FinalOffsetRevisionId) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view, "_actionConfirmationPending") |
| 140 | if | 조건에 따라 분기합니다: if (outcome == "THROW") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { outcome, fake.Snapshot.LastSaveVerificationCode, currentMode = MeasurementMapMode(view) }) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 143 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkFinalOutcomeCases"]
 N0["L105 foreach"]
 M -->|포함| N0
 N1["L108 if"]
 N0 -->|포함| N1
 N2["L109 if"]
 N0 -->|포함| N2
 N3["L111 try"]
 N0 -->|포함| N3
 N4["L114 switch-expression"]
 N3 -->|포함| N4
 N5["L119 switch-expression"]
 N4 -->|포함| N5
 N6["L128 if"]
 N3 -->|포함| N6
 N7["L133 if"]
 N3 -->|포함| N7
 N8["L140 if"]
 N3 -->|포함| N8
 N9["L143 finally"]
 N3 -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBulkFinalLayoutCases` · L147–167

[tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:147–167](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L147-L167)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunBulkFinalLayoutCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:153:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 152 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | BulkFinalVerified | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | BulkFinalState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 152 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 152 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | view.FindName | unresolved | None |
| 155 | view.FindName | unresolved | None |
| 155 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | view.FindName | unresolved | None |
| 156 | view.FindName | unresolved | None |
| 157 | view.FindName | unresolved | None |
| 157 | view.FindName | unresolved | None |
| 158 | info.TransformToAncestor(pane).TransformBounds | unresolved | None |
| 158 | info.TransformToAncestor | unresolved | None |
| 158 | new Rect | unresolved | None |
| 159 | Test | candidate | OverloadResolutionFailure |
| 160 | new TextBlock | unresolved | None |
| 161 | probe.Measure | unresolved | None |
| 161 | new Size | unresolved | None |
| 162 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | info.Text.Split | unresolved | None |
| 163 | Render | candidate | OverloadResolutionFailure |
| 163 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 163 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 165 | window.Close | unresolved | None |
| 165 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 149 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[] { "Dark", "Light" }) |
| 150 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[] { (W: 1120d, H: 560d, Name: "notebook"), (W: 1490d, H: 900d, Name: "wide") }) |
| 152 | assignment | 값을 대상에 대입합니다: DataContext = new FakeController(state) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalVerified(BulkFinalState()) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalState() |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = new FakeController(state) } |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view, size.W, size.H) |
| 152 | local-declaration | 지역 변수를 선언합니다: var state = BulkFinalVerified(BulkFinalState()); |
| 152 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = new FakeController(state) }; |
| 152 | local-declaration | 지역 변수를 선언합니다: var window = HostRepresentativeView(view, size.W, size.H); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: state = BulkFinalVerified(BulkFinalState()) |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = new FakeController(state) } |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: window = HostRepresentativeView(view, size.W, size.H) |
| 153 | try | 예외 처리 범위입니다: try |
| 155 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("LeftInspectorSection")).IsExpanded = true |
| 155 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("LeftPaneTabs")).SelectedIndex = 2 |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftPaneTabs") |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 156 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 156 | local-declaration | 지역 변수를 선언합니다: var scroll = (ScrollViewer)view.FindName("WorkspaceScroll"); |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: scroll = (ScrollViewer)view.FindName("WorkspaceScroll") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalOffsetInfoText") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorScroll") |
| 157 | local-declaration | 지역 변수를 선언합니다: var info = (TextBlock)view.FindName("FinalOffsetInfoText"); |
| 157 | local-declaration | 지역 변수를 선언합니다: var pane = (ScrollViewer)view.FindName("LeftInspectorScroll"); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: info = (TextBlock)view.FindName("FinalOffsetInfoText") |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: pane = (ScrollViewer)view.FindName("LeftInspectorScroll") |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.TransformToAncestor(pane).TransformBounds(new Rect(0, 0, info.ActualWidth, info.ActualHeight)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.TransformToAncestor(pane) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, info.ActualWidth, info.ActualHeight) |
| 158 | local-declaration | 지역 변수를 선언합니다: var bounds = info.TransformToAncestor(pane).TransformBounds(new Rect(0, 0, info.ActualWidth, info.ActualHeight)); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: bounds = info.TransformToAncestor(pane).TransformBounds(new Rect(0, 0, info.ActualWidth, info.ActualHeight)) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_verified_status_fits_without_displacing_map_" + theme + "_" + size.Name, info.IsVisible && bounds.Top >= -1 && bounds.Bottom <= pane.ViewportHeight + 1 && map.ActualWidth >= 350 && map.ActualHeight >= 15… |
| 160 | assignment | 값을 대상에 대입합니다: Text = info.Text |
| 160 | assignment | 값을 대상에 대입합니다: FontFamily = info.FontFamily |
| 160 | assignment | 값을 대상에 대입합니다: FontSize = info.FontSize |
| 160 | assignment | 값을 대상에 대입합니다: FontWeight = info.FontWeight |
| 160 | assignment | 값을 대상에 대입합니다: FontStyle = info.FontStyle |
| 160 | assignment | 값을 대상에 대입합니다: FontStretch = info.FontStretch |
| 160 | assignment | 값을 대상에 대입합니다: TextWrapping = info.TextWrapping |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = info.Text, FontFamily = info.FontFamily, FontSize = info.FontSize, FontWeight = info.FontWeight, FontStyle = info.FontStyle, FontStretch = info.FontStretch, TextWrapping = info.TextWrapping } |
| 160 | local-declaration | 지역 변수를 선언합니다: var probe = new TextBlock { Text = info.Text, FontFamily = info.FontFamily, FontSize = info.FontSize, FontWeight = info.FontWeight, FontStyle = info.FontStyle, FontStretch = info.FontStretch, TextWrapping = info.TextWrapping }; |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: probe = new TextBlock { Text = info.Text, FontFamily = info.FontFamily, FontSize = info.FontSize, FontWeight = info.FontWeight, FontStyle = info.FontStyle, FontStretch = info.FontStretch, TextWrapping = info.TextWrapping } |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: probe.Measure(new Size(info.ActualWidth, double.PositiveInfinity)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(info.ActualWidth, double.PositiveInfinity) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("bulk_final_status_glyphs_are_not_clipped_inside_height_limit_" + theme + "_" + size.Name, info.Text.Split('\n').Length == 2 && probe.DesiredSize.Height <= info.ActualHeight + 1) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.Text.Split('\n') |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "bulk-final-" + size.Name + "-" + theme.ToLowerInvariant() + ".png") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new { theme, size.Name, map.ActualWidth, map.ActualHeight, statusHeight = info.ActualHeight }) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 165 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBulkFinalLayoutCases"]
 N0["L149 foreach"]
 M -->|포함| N0
 N1["L150 foreach"]
 N0 -->|포함| N1
 N2["L153 try"]
 N1 -->|포함| N2
 N3["L165 finally"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
