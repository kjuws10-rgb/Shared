# tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 58b6266fe53adc7fb022ab61409ccd27c9e9a3726ac8258cf2690afbd3f24cef |
| 파일 분류 | code |
| 원본 크기/행 | 15,504 bytes / 122 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/625ec864bf877c33c6b6.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–122 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MeasurementMapMode | MethodDeclaration | L12–12 | string Program.MeasurementMapMode(Drilling.UI.Views.CManualInspectionView) |
| ReplacementReport | MethodDeclaration | L13–20 | int Program.ReplacementReport(string, object?) |
| ReplacementUiState | MethodDeclaration | L21–26 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.ReplacementUiState() |
| ReplacementWorkflow | MethodDeclaration | L27–33 | int Program.ReplacementWorkflow() |
| RunReplacementSurfaceChecks | MethodDeclaration | L34–79 | void Program.RunReplacementSurfaceChecks(System.Collections.Generic.List<object>) |
| RunReplacementStageChecks | MethodDeclaration | L80–105 | void Program.RunReplacementStageChecks(System.Collections.Generic.List<object>) |
| Click | LocalFunctionStatement | L86–86 | void Click(string) |
| RunReplacementLayouts | MethodDeclaration | L106–121 | void Program.RunReplacementLayouts(System.Collections.Generic.List<object>) |
| Fits | LocalFunctionStatement | L115–115 | bool Fits(string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `MeasurementMapMode` · L12–12

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.MeasurementMapMode(Drilling.UI.Views.CManualInspectionView) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | Drilling.UI.Views.CManualInspectionView | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | view.FindName | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>((CManualInspectionMapControl)view.FindName("PositionMap"),"_colorMode") |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReplacementReport` · L13–20

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:13–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L13-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ReplacementReport(string, object?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| observations | object? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 16 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 16 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 16 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 16 | File.ReadAllBytes | unresolved | None |
| 16 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 17 | File.WriteAllText | unresolved | None |
| 17 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 17 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, object? observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, object? observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 18 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 19 | Console.WriteLine | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | local-declaration | 지역 변수를 선언합니다: var files = new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"}; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: files = new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"} |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file))) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,file)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,file) |
| 16 | local-declaration | 지역 변수를 선언합니다: var hashes = files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: hashes = files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-"+name+"-results.json") |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-"+name+"-results.json"),JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual sour… |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual source-linked WPF controls/themes, synthetic immutable snapshots and fa… |
| 18 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(name+" UI: "+(Checks.Count-_failures)+"/"+Checks.Count) |
| 19 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 19 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReplacementUiState` · L21–26

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:21–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L21-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.ReplacementUiState() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | CellCsvState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | state.Points.Select(point=>point with{ReferenceFinalXUm=point.WorkingXUm,ReferenceFinalYUm=point.WorkingYUm}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 24 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 25 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 25 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvState() |
| 23 | local-declaration | 지역 변수를 선언합니다: var state=CellCsvState(); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: state=CellCsvState() |
| 24 | assignment | 값을 대상에 대입합니다: Version=800 |
| 24 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select(point=>point with{ReferenceFinalXUm=point.WorkingXUm,ReferenceFinalYUm=point.WorkingYUm}).ToArray() |
| 24 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=point.WorkingXUm |
| 24 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=point.WorkingYUm |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point with{ReferenceFinalXUm=point.WorkingXUm,ReferenceFinalYUm=point.WorkingYUm}).ToArray() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point with{ReferenceFinalXUm=point.WorkingXUm,ReferenceFinalYUm=point.WorkingYUm}) |
| 24 | return | 호출자에게 값 또는 제어를 반환합니다: return state with {Version=800,Points=state.Points.Select(point=>point with{ReferenceFinalXUm=point.WorkingXUm,ReferenceFinalYUm=point.WorkingYUm}).ToArray(), CellBulkEligibleCounts=new Dictionary<int,int>{{1,2},{2,1}},CellBulkSum |
| 25 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>{{1,2},{2,1}} |
| 25 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>{{1,"Cell 1 · 편차 대체 2점"},{2,"Cell 2 · 편차 대체 1점"}} |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>{{1,2},{2,1}} |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>{{1,"Cell 1 · 편차 대체 2점"},{2,"Cell 2 · 편차 대체 1점"}} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReplacementWorkflow` · L27–33

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:27–33](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L27-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ReplacementWorkflow() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 29 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 30 | RunReplacementSurfaceChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | RunReplacementStageChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | RunReplacementLayouts | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 32 | ReplacementReport | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 29 | local-declaration | 지역 변수를 선언합니다: var observations=new List<object>(); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: observations=new List<object>() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunReplacementSurfaceChecks(observations) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunReplacementStageChecks(observations) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunReplacementLayouts(observations) |
| 30 | try | 예외 처리 범위입니다: try |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_unexpected_exception",false,error.ToString()) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 31 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementReport("replacement-workflow",observations) |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return ReplacementReport("replacement-workflow",observations); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReplacementWorkflow"]
 N0["L30 try"]
 M -->|포함| N0
 N1["L31 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunReplacementSurfaceChecks` · L34–79

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:34–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L34-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunReplacementSurfaceChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 36 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | ReplacementUiState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 37 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 37 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | view.FindName | unresolved | None |
| 40 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | ((TextBlock)view.FindName("MeasurementLevelLabel")).Text.Contains | unresolved | None |
| 40 | view.FindName | unresolved | None |
| 42 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | view.FindName | unresolved | None |
| 43 | ((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object>().Select(item=>item.GetType().GetProperty("Value")!.GetValue(item)?.ToString()).ToArray | unresolved | None |
| 43 | ((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object>().Select | unresolved | None |
| 43 | ((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object> | unresolved | None |
| 43 | view.FindName | unresolved | None |
| 43 | item.GetType().GetProperty("Value")!.GetValue | unresolved | None |
| 43 | item.GetType().GetProperty | unresolved | None |
| 43 | item.GetType | unresolved | None |
| 43 | .ToString | unresolved | None |
| 44 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | choices.SequenceEqual | unresolved | None |
| 45 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | view.FindName | unresolved | None |
| 45 | view.FindName | unresolved | None |
| 45 | ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains | unresolved | None |
| 45 | view.FindName | unresolved | None |
| 46 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains | unresolved | None |
| 46 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString | unresolved | None |
| 46 | view.FindName | unresolved | None |
| 46 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains | unresolved | None |
| 46 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString | unresolved | None |
| 46 | view.FindName | unresolved | None |
| 48 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1889 |
| 49 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,savedOnly,"level",state)).Color.ToString | unresolved | None |
| 49 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 51 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 51 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 55 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1889 |
| 59 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IEnumerable<<anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>>(System.Collections.Generic.IEnumerable<<anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>, System.Text.Json.JsonSerializerOptions?) |
| 59 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, <anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, <anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>) |
| 60 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 60 | Invoke | candidate | OverloadResolutionFailure |
| 60 | new RoutedEventArgs | unresolved | None |
| 61 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 63 | ((Button)view.FindName("CopyReferenceButton")).RaiseEvent | unresolved | None |
| 63 | view.FindName | unresolved | None |
| 63 | new RoutedEventArgs | unresolved | None |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | message.Contains | resolved | bool string.Contains(string) |
| 65 | message.Contains | resolved | bool string.Contains(string) |
| 65 | message.Contains | resolved | bool string.Contains(string) |
| 65 | message.Contains | resolved | bool string.Contains(string) |
| 66 | ((Button)view.FindName("CopyReferenceButton")).RaiseEvent | unresolved | None |
| 66 | view.FindName | unresolved | None |
| 66 | new RoutedEventArgs | unresolved | None |
| 66 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | fake.Calls[0].Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 68 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IEnumerable<<anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>>(System.Collections.Generic.IEnumerable<<anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>, System.Text.Json.JsonSerializerOptions?) |
| 68 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<<anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, <anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, <anonymous type: string OriginalJudge, double? OriginalXUm, double? OriginalYUm>>) |
| 69 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=state.Version,CurrentCellNo=1,Keys=[target.Key]})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 73 | ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=state.Version,CurrentCellNo=1,Keys=[target.Key]})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 73 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 74 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 75 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 78 | window.Close | unresolved | None |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementUiState() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 36 | local-declaration | 지역 변수를 선언합니다: var state=ReplacementUiState(); |
| 36 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: state=ReplacementUiState() |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 37 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 37 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 37 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view) |
| 38 | try | 예외 처리 범위입니다: try |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_constructor_has_single_measurement_color_no_mode_combo",view.FindName("ColorFilter") is null&&MeasurementMapMode(view)=="level"&&((TextBlock)view.FindName("MeasurementLevelLabel")).Text.Contains("측정 편차"… |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ColorFilter") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("MeasurementLevelLabel")).Text.Contains("측정 편차") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MeasurementLevelLabel") |
| 41 | foreach | 컬렉션 요소를 순회합니다: foreach (var name in new[]{"CalculateButton","ValidateButton","ApplyButton","AllowManualCheck","CorrectionPaneTabs","CandidateGrid","ValidationText","ShowFinalOffsetsButton","InitScopeCombo","InitCellCombo","InitHeadCombo","PointA |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_removed_control_"+name,view.FindName(name) is null) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object>().Select(item=>item.GetType().GetProperty("Value")!.GetValue(item)?.ToString()).ToArray() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object>().Select(item=>item.GetType().GetProperty("Value")!.GetValue(item)?.ToString()) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object>() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterDataCombo") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Value")!.GetValue(item) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Value") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 43 | local-declaration | 지역 변수를 선언합니다: var choices=((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object>().Select(item=>item.GetType().GetProperty("Value")!.GetValue(item)?.ToString()).ToArray(); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: choices=((ComboBox)view.FindName("ScatterDataCombo")).Items.Cast<object>().Select(item=>item.GetType().GetProperty("Value")!.GetValue(item)?.ToString()).ToArray() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_scatter_only_measurement_and_original",choices.SequenceEqual(new[]{"WORKING","ORIGINAL"})) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: choices.SequenceEqual(new[]{"WORKING","ORIGINAL"}) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_csv_source_is_noninteractive_badge",view.FindName("FinalCsvSourceButton") is null&&view.FindName("FinalCsvSourceBadge") is Border&&((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains(state.Fi… |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceButton") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains(state.FinalOffsetFileName) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceText") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_badge_has_exact_saved_path_sha_but_no_action",((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains(state.FinalOffsetFilePath)&&((Border)view.FindName("FinalCsvSourceBadge")).ToolT… |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains(state.FinalOffsetFilePath) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains(state.FinalOffsetContentSha256) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 47 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 47 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 47 | assignment | 값을 대상에 대입합니다: OriginalXUm=null |
| 47 | assignment | 값을 대상에 대입합니다: OriginalYUm=null |
| 47 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 47 | assignment | 값을 대상에 대입합니다: OriginalJudge="UNMEASURED" |
| 47 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 47 | assignment | 값을 대상에 대입합니다: BaseXUm=100 |
| 47 | assignment | 값을 대상에 대입합니다: BaseYUm=200 |
| 47 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 47 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 47 | local-declaration | 지역 변수를 선언합니다: var savedOnly=state.Points[0] with{WorkingXUm=null,WorkingYUm=null,OriginalXUm=null,OriginalYUm=null,WorkingJudge="UNMEASURED",OriginalJudge="UNMEASURED",HasAppliedOffset=true,BaseXUm=100,BaseYUm=200,ReferenceFinalXUm=null,Referen |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: savedOnly=state.Points[0] with{WorkingXUm=null,WorkingYUm=null,OriginalXUm=null,OriginalYUm=null,WorkingJudge="UNMEASURED",OriginalJudge="UNMEASURED",HasAppliedOffset=true,BaseXUm=100,BaseYUm=200,ReferenceFinalXUm=null,ReferenceFi |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_old_saved_B_only_has_no_measurement_or_level",savedOnly.MeasurementXUm is null&&!savedOnly.HasMeasurementHistory&&CManualInspectionDrawing.Level(savedOnly,state)==-1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(savedOnly,state) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_old_saved_B_only_is_gray",((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,savedOnly,"level",state)).Color.ToString()=="#FFDBE4EA") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,savedOnly,"level",state)).Color.ToString() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view,savedOnly,"level",state) |
| 50 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 50 | assignment | 값을 대상에 대입합니다: IsOperatorResult=true |
| 50 | assignment | 값을 대상에 대입합니다: Source="OPERATOR" |
| 50 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 50 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-8 |
| 50 | local-declaration | 지역 변수를 선언합니다: var malformedOk=savedOnly with{WorkingJudge="OK",IsOperatorResult=true,Source="OPERATOR",ReferenceFinalXUm=12,ReferenceFinalYUm=-8}; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: malformedOk=savedOnly with{WorkingJudge="OK",IsOperatorResult=true,Source="OPERATOR",ReferenceFinalXUm=12,ReferenceFinalYUm=-8} |
| 51 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 51 | assignment | 값을 대상에 대입합니다: Points=[malformedOk] |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=state.Version+1,Points=[malformedOk]}) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","OK") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 52 | local-declaration | 지역 변수를 선언합니다: var okCount=Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Count; |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: okCount=Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Count |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","UNMEASURED") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 53 | local-declaration | 지역 변수를 선언합니다: var emptyCount=Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Count; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: emptyCount=Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Count |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_no_xy_OK_marker_is_unmeasured_and_never_in_OK_filter",okCount==0&&emptyCount==1&&malformedOk.MeasurementXUm is null) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","ALL") |
| 57 | assignment | 값을 대상에 대입합니다: WorkingXUm=0 |
| 57 | assignment | 값을 대상에 대입합니다: WorkingYUm=0 |
| 57 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 57 | local-declaration | 지역 변수를 선언합니다: var zero=savedOnly with{WorkingXUm=0,WorkingYUm=0,WorkingJudge="OK"}; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: zero=savedOnly with{WorkingXUm=0,WorkingYUm=0,WorkingJudge="OK"} |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_real_measured_zero_keeps_level",zero.HasMeasurementHistory&&zero.MeasurementXUm==0&&CManualInspectionDrawing.Level(zero,state)==0) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(zero,state) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points.Select(point=>new{point.OriginalJudge,point.OriginalXUm,point.OriginalYUm})) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>new{point.OriginalJudge,point.OriginalXUm,point.OriginalYUm}) |
| 59 | local-declaration | 지역 변수를 선언합니다: var reference=state.Points[0]; |
| 59 | local-declaration | 지역 변수를 선언합니다: var target=state.Points[1]; |
| 59 | local-declaration | 지역 변수를 선언합니다: var raw=JsonSerializer.Serialize(state.Points.Select(point=>new{point.OriginalJudge,point.OriginalXUm,point.OriginalYUm})); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: reference=state.Points[0] |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: target=state.Points[1] |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: raw=JsonSerializer.Serialize(state.Points.Select(point=>new{point.OriginalJudge,point.OriginalXUm,point.OriginalYUm})) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([reference.Key],reference.Key)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([reference.Key],reference.Key) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([target.Key],target.Key)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([target.Key],target.Key) |
| 62 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,text,_)=>{message=text;confirms++;return false;} |
| 62 | assignment | 값을 대상에 대입합니다: message=text |
| 62 | local-declaration | 지역 변수를 선언합니다: string message=""; |
| 62 | local-declaration | 지역 변수를 선언합니다: var confirms=0; |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: message="" |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: confirms=0 |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("CopyReferenceButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_copy_cancel_has_confirmation_and_no_dispatch",confirms==1&&fake.Calls.Count==0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_copy_explains_delta_absolute_stage_not_immediate_save",message.Contains("편차 Δ")&&message.Contains("기존 Review Offset에 복사한 편차를 반영")&&message.Contains("아직 CSV")&&message.Contains("일괄 보정")) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.Contains("편차 Δ") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.Contains("기존 Review Offset에 복사한 편차를 반영") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.Contains("아직 CSV") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: message.Contains("일괄 보정") |
| 66 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>true |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("CopyReferenceButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_copy_only_dispatches_copy_not_apply",fake.Calls.Count==1&&fake.Calls[0].Action==EN_MANUAL_INSPECTION_UI_ACTION.CopyReference&&fake.Calls[0].Request.Keys.SequenceEqual([target.Key])) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.Keys.SequenceEqual([target.Key]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_copy_keeps_saved_csv_and_original_raw_unchanged_in_ui",fake.Snapshot.FinalOffsetRevisionId==state.FinalOffsetRevisionId&&JsonSerializer.Serialize(fake.Snapshot.Points.Select(point=>new{point.OriginalJud… |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(fake.Snapshot.Points.Select(point=>new{point.OriginalJudge,point.OriginalXUm,point.OriginalYUm})) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(point=>new{point.OriginalJudge,point.OriginalXUm,point.OriginalYUm}) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ReferenceValues",reference) |
| 69 | local-declaration | 지역 변수를 선언합니다: var values=((double?,double?))Invoke(view,"ReferenceValues",reference)!; |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: values=((double?,double?))Invoke(view,"ReferenceValues",reference)! |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_preview_uses_current_delta_not_B_plus_delta",values==(2d,1d)) |
| 71 | local-declaration | 지역 변수를 선언합니다: var old=fake.Calls.Count; |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: old=fake.Calls.Count |
| 72 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.Calculate,EN_MANUAL_INSPECTION_UI_ACTION.Validate,EN_MANUAL_INSPECTION_UI_ACTION.Apply,EN_MANUAL_INSPECTION_UI_ACTION.ApplySelectedOffsets}) |
| 73 | assignment | 값을 대상에 대입합니다: ExpectedVersion=state.Version |
| 73 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 73 | assignment | 값을 대상에 대입합니다: Keys=[target.Key] |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=state.Version,CurrentCellNo=1,Keys=[target.Key]})!).GetAwaiter().GetResult() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=state.Version,CurrentCellNo=1,Keys=[target.Key]})!).GetAwaiter() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=state.Version,CurrentCellNo=1,Keys=[target.Key]}) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=state.Version,CurrentCellNo=1,Keys=[target.Key]} |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_removed_step_actions_cannot_bypass_single_save_from_view",fake.Calls.Count==old) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","NG") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_judge_filter_stays_separate_from_fixed_level",Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All(point=>point.WorkingJudge=="NG")&&MeasurementMapMode(view)=="level") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").All(point=>point.WorkingJudge=="NG") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{surface="measurement-only",choices,copyRequests=fake.Calls.Count}) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 78 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunReplacementSurfaceChecks"]
 N0["L38 try"]
 M -->|포함| N0
 N1["L41 foreach"]
 N0 -->|포함| N1
 N2["L72 foreach"]
 N0 -->|포함| N2
 N3["L78 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunReplacementStageChecks` · L80–105

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:80–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L80-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunReplacementStageChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 82 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | ReplacementUiState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 82 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 82 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,new CManualInspectionUiRequest{ExpectedVersion=state.Version})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 88 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,new CManualInspectionUiRequest{ExpectedVersion=state.Version})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 88 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 89 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | ((Button)view.FindName("OffsetInitButton")).ToolTip.ToString()!.Contains | unresolved | None |
| 90 | ((Button)view.FindName("OffsetInitButton")).ToolTip.ToString | unresolved | None |
| 90 | view.FindName | unresolved | None |
| 91 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 91 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Test | candidate | OverloadResolutionFailure |
| 92 | view.FindName | unresolved | None |
| 92 | view.FindName | unresolved | None |
| 92 | .ToString | unresolved | None |
| 92 | ((TextBlock)view.FindName("SaveStatusText")).Text.Contains | unresolved | None |
| 92 | view.FindName | unresolved | None |
| 93 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 93 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 93 | description.Contains | resolved | bool string.Contains(string) |
| 93 | description.Contains | resolved | bool string.Contains(string) |
| 94 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Test | candidate | OverloadResolutionFailure |
| 94 | view.FindName | unresolved | None |
| 94 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 96 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 96 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 97 | fake.Calls.Last().Request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 97 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 97 | description.Contains | resolved | bool string.Contains(string) |
| 97 | description.Contains | resolved | bool string.Contains(string) |
| 97 | description.Contains | resolved | bool string.Contains(string) |
| 98 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 99 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Test | candidate | OverloadResolutionFailure |
| 100 | view.FindName | unresolved | None |
| 100 | ((TextBlock)view.FindName("SaveStatusText")).Text.Contains | unresolved | None |
| 100 | view.FindName | unresolved | None |
| 101 | Invoke | candidate | OverloadResolutionFailure |
| 101 | new RoutedEventArgs | unresolved | None |
| 101 | view.FindName | unresolved | None |
| 101 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | menu.Items.OfType<MenuItem>().Count | unresolved | None |
| 101 | menu.Items.OfType<MenuItem> | unresolved | None |
| 101 | menu.Items.OfType<MenuItem>().All | unresolved | None |
| 101 | menu.Items.OfType<MenuItem> | unresolved | None |
| 102 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 104 | window.Close | unresolved | None |
| 104 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementUiState() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 82 | local-declaration | 지역 변수를 선언합니다: var state=ReplacementUiState(); |
| 82 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 82 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 82 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: state=ReplacementUiState() |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view) |
| 83 | try | 예외 처리 범위입니다: try |
| 85 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,text,_)=>{confirms++;description=text;return true;} |
| 85 | assignment | 값을 대상에 대입합니다: description=text |
| 85 | local-declaration | 지역 변수를 선언합니다: var confirms=0; |
| 85 | local-declaration | 지역 변수를 선언합니다: string description=""; |
| 85 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: confirms=0 |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: description="" |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",0) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_overview_never_saves_whole_model",fake.Calls.Count==0&&confirms==0) |
| 88 | assignment | 값을 대상에 대입합니다: ExpectedVersion=state.Version |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,new CManualInspectionUiRequest{ExpectedVersion=state.Version})!).GetAwaiter().GetResult() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,new CManualInspectionUiRequest{ExpectedVersion=state.Version})!).GetAwaiter() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle,new CManualInspectionUiRequest{ExpectedVersion=state.Version}) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=state.Version} |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_overview_import_without_cell_is_rejected",fake.Calls.Count==0) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("OffsetInitButton") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_init_dispatches_current_cell_without_modal_and_describes_immediate_reset",fake.Calls.Count==1&&confirms==0&&fake.Calls[0].Action==EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets&&fake.Calls[0].Request.… |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("OffsetInitButton")).ToolTip.ToString()!.Contains("마지막 저장 Review Offset까지 값 없음으로 즉시 저장") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("OffsetInitButton")).ToolTip.ToString() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("OffsetInitButton") |
| 91 | assignment | 값을 대상에 대입합니다: Version=801 |
| 91 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 91 | assignment | 값을 대상에 대입합니다: OffsetInitPending=true |
| 91 | assignment | 값을 대상에 대입합니다: PendingOffsetCellNo=1 |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(pending) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 91 | local-declaration | 지역 변수를 선언합니다: var pending=state with{Version=801,IsOffsetEditPending=true,OffsetInitPending=true,PendingOffsetCellNo=1}; |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: pending=state with{Version=801,IsOffsetEditPending=true,OffsetInitPending=true,PendingOffsetCellNo=1} |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_pending_current_cell_exposes_one_bulk_save_and_cancel",((Button)view.FindName("BulkApplyButton")).IsEnabled&&((Button)view.FindName("OffsetInitButton")).Tag?.ToString()=="CancelOffsetEdit"&&((TextBlock)… |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("OffsetInitButton") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("SaveStatusText")).Text.Contains("미저장") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SaveStatusText") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_pending_init_uses_bulk_with_same_explicit_cell",fake.Calls.Count==2&&fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.BulkApply&&fake.Calls.Last().Request.CurrentCellNo==1&&description.Contains(… |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains("값 없음") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains("다른 Cell") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",2) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_pending_other_cell_blocks_save",!((Button)view.FindName("BulkApplyButton")).IsEnabled) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_programmatic_other_cell_click_also_cannot_leak_scope",fake.Calls.Count==before) |
| 94 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("OffsetInitButton") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_cancel_is_nonmoving_no_modal_and_keeps_csv",fake.Calls.Count==before+1&&fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit&&fake.Snapshot.FinalOffsetRevisionId==state.FinalOffsetR… |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 96 | assignment | 값을 대상에 대입합니다: Version=802 |
| 96 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=802}) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"HeadFilter","2") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","NG") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_bulk_filters_do_not_change_current_cell_scope",fake.Calls.Count==before+1&&fake.Calls.Last().Request.CurrentCellNo==1&&fake.Calls.Last().Request.CellNos.SequenceEqual([1])&&description.Contains("표시한 Cel… |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last().Request.CellNos.SequenceEqual([1]) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains("표시한 Cell 전체") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains("F = B + Δ") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: description.Contains("실측·대표 복사") |
| 98 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{Invoke(view,"SetMapCellScope",2);return true;} |
| 98 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("BulkApplyButton") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_cell_change_inside_modal_rejects_same_version_save",fake.Calls.Count==before) |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 99 | assignment | 값을 대상에 대입합니다: Version=803 |
| 99 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 99 | assignment | 값을 대상에 대입합니다: PendingOffsetCellNo=1 |
| 99 | assignment | 값을 대상에 대입합니다: OffsetInitPending=false |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=803,IsOffsetEditPending=true,PendingOffsetCellNo=1,OffsetInitPending=false}) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_import_stage_has_same_single_save_path",((Button)view.FindName("BulkApplyButton")).IsEnabled&&((TextBlock)view.FindName("SaveStatusText")).Text.Contains("가져온 편차")) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("SaveStatusText")).Text.Contains("가져온 편차") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SaveStatusText") |
| 101 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Files_Click",view,new RoutedEventArgs()) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_pending_import_disables_both_file_actions",menu.Items.OfType<MenuItem>().Count()==2&&menu.Items.OfType<MenuItem>().All(item=>!item.IsEnabled)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Count() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().All(item=>!item.IsEnabled) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 101 | local-declaration | 지역 변수를 선언합니다: var menu=((Button)view.FindName("FilesButton")).ContextMenu!; |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: menu=((Button)view.FindName("FilesButton")).ContextMenu! |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{stage="current-cell",fake.Calls.Count,confirms}) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 104 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunReplacementStageChecks"]
 N0["L83 try"]
 M -->|포함| N0
 N1["L104 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Click` · L86–86

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Click(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 86 | ((Button)view.FindName(name)).RaiseEvent | unresolved | None |
| 86 | view.FindName | unresolved | None |
| 86 | new RoutedEventArgs | unresolved | None |
| 86 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName(name)).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunReplacementLayouts` · L106–121

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:106–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L106-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunReplacementLayouts(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | ReplacementUiState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 110 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 110 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | view.FindName | unresolved | None |
| 113 | view.FindName | unresolved | None |
| 113 | view.FindName | unresolved | None |
| 113 | view.FindName | unresolved | None |
| 113 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | view.FindName | unresolved | None |
| 114 | view.FindName | unresolved | None |
| 114 | view.FindName | unresolved | None |
| 116 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | new[]{"BulkApplyButton","OffsetInitButton","RollbackButton","RedoOffsetsButton","SaveStatusText"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 117 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | ResourceColor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Render | candidate | OverloadResolutionFailure |
| 118 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 118 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 119 | window.Close | unresolved | None |
| 119 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 108 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 108 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[]{(W:1120d,H:560d,Name:"notebook"),(W:1490d,H:900d,Name:"wide")}) |
| 110 | assignment | 값을 대상에 대입합니다: DataContext=new FakeController(state) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementUiState() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=new FakeController(state)} |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,size.W,size.H) |
| 110 | local-declaration | 지역 변수를 선언합니다: var state=ReplacementUiState(); |
| 110 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=new FakeController(state)}; |
| 110 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view,size.W,size.H); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: state=ReplacementUiState() |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=new FakeController(state)} |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view,size.W,size.H) |
| 111 | try | 예외 처리 범위입니다: try |
| 113 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("LeftInspectorSection")).IsExpanded=true |
| 113 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=true |
| 113 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("LeftPaneTabs")).SelectedIndex=0 |
| 113 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("RightPaneTabs")).SelectedIndex=2 |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftPaneTabs") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("RightPaneTabs") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorScroll") |
| 114 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 114 | local-declaration | 지역 변수를 선언합니다: var scroll=(ScrollViewer)view.FindName("WorkspaceScroll"); |
| 114 | local-declaration | 지역 변수를 선언합니다: var panel=(ScrollViewer)view.FindName("InspectorScroll"); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: scroll=(ScrollViewer)view.FindName("WorkspaceScroll") |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: panel=(ScrollViewer)view.FindName("InspectorScroll") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_single_correction_panel_fits_without_scroll_"+theme+"_"+size.Name,new[]{"BulkApplyButton","OffsetInitButton","RollbackButton","RedoOffsetsButton","SaveStatusText"}.All(Fits)&&scroll.ComputedVerticalScro… |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"BulkApplyButton","OffsetInitButton","RollbackButton","RedoOffsetsButton","SaveStatusText"}.All(Fits) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("replacement_fixed_level_theme_unchanged_"+theme+"_"+size.Name,MeasurementMapMode(view)=="level"&&ResourceColor("PanelBackgroundBrush")== (theme=="Dark"?"#FF20262D":"#FFFFFFFF")) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResourceColor("PanelBackgroundBrush") |
| 117 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?"#FF20262D":"#FFFFFFFF" |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"replacement-"+size.Name+"-"+theme.ToLowerInvariant()+".png") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{theme,size.Name,map.ActualWidth,map.ActualHeight}) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 119 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunReplacementLayouts"]
 N0["L108 foreach"]
 M -->|포함| N0
 N1["L108 foreach"]
 M -->|포함| N1
 N2["L111 try"]
 N0 -->|포함| N2
 N3["L119 finally"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Fits` · L115–115

[tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L115-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Fits(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | view.FindName | unresolved | None |
| 115 | item.TransformToAncestor(panel).TransformBounds | unresolved | None |
| 115 | item.TransformToAncestor | unresolved | None |
| 115 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.TransformToAncestor(panel).TransformBounds(new Rect(item.RenderSize)) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.TransformToAncestor(panel) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(item.RenderSize) |
| 115 | local-declaration | 지역 변수를 선언합니다: var item=(FrameworkElement)view.FindName(name); |
| 115 | local-declaration | 지역 변수를 선언합니다: var b=item.TransformToAncestor(panel).TransformBounds(new Rect(item.RenderSize)); |
| 115 | return | 호출자에게 값 또는 제어를 반환합니다: return item.IsVisible&&b.Top>=-1&&b.Bottom<=panel.ViewportHeight+1; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: item=(FrameworkElement)view.FindName(name) |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: b=item.TransformToAncestor(panel).TransformBounds(new Rect(item.RenderSize)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
