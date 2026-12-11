# tests/ManualInspection/UiHarness/CellOverviewCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 726f9f2f980c2f48d737d421efc16a1b5a5fc4f4c8428577b36239bd92592a86 |
| 파일 분류 | code |
| 원본 크기/행 | 73,731 bytes / 658 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/8e343896b4fcf3647e47.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 12–658 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| CellOverview | MethodDeclaration | L14–35 | int Program.CellOverview() |
| RunScatterAxisChecks | MethodDeclaration | L36–82 | void Program.RunScatterAxisChecks(System.Collections.Generic.List<object>) |
| At | LocalFunctionStatement | L39–39 | Drilling.UI.Views.CManualInspectionUiPoint At(string, double, double) |
| X | LocalFunctionStatement | L60–60 | double X() |
| Y | LocalFunctionStatement | L61–61 | double Y() |
| RunCellOverviewViewChecks | MethodDeclaration | L83–241 | void Program.RunCellOverviewViewChecks(System.Collections.Generic.List<object>) |
| Refresh | LocalFunctionStatement | L91–91 | void Refresh() |
| Choose | LocalFunctionStatement | L92–92 | void Choose(int) |
| Click | LocalFunctionStatement | L93–93 | void Click(string) |
| HeaderAt | LocalFunctionStatement | L101–105 | Point HeaderAt(int) |
| DragCell | LocalFunctionStatement | L107–114 | void DragCell(int) |
| Screen | LocalFunctionStatement | L110–110 | Point Screen(Point) |
| RunRotatedCellChecks | MethodDeclaration | L242–258 | void Program.RunRotatedCellChecks(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.List<object>) |
| OverviewSnapshot | MethodDeclaration | L259–268 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.OverviewSnapshot() |
| RunOverviewPointerGestureChecks | MethodDeclaration | L269–363 | void Program.RunOverviewPointerGestureChecks(System.Collections.Generic.List<object>) |
| Configure | LocalFunctionStatement | L276–281 | void Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>?, bool) |
| Screen | LocalFunctionStatement | L282–282 | Point Screen(Point) |
| Centre | LocalFunctionStatement | L283–284 | Point Centre(string) |
| Header | LocalFunctionStatement | L285–286 | Point Header(int) |
| Down | LocalFunctionStatement | L287–287 | void Down(Point, ModifierKeys) |
| Up | LocalFunctionStatement | L288–288 | void Up(Point) |
| Click | LocalFunctionStatement | L289–289 | void Click(Point, ModifierKeys) |
| RunEmptyReviewMenuChecks | MethodDeclaration | L364–400 | void Program.RunEmptyReviewMenuChecks() |
| RunMapKeyboardChecks | MethodDeclaration | L402–513 | void Program.RunMapKeyboardChecks() |
| Publish | LocalFunctionStatement | L409–409 | void Publish() |
| Configure | LocalFunctionStatement | L416–417 | void Configure(Drilling.UI.Views.CManualInspectionUiSnapshot?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>?, string?) |
| KeyPress | LocalFunctionStatement | L418–419 | bool KeyPress(Key, ModifierKeys, bool) |
| Point | LocalFunctionStatement | L420–420 | string Point(int, int, int) |
| RunPersistentCellLabelChecks | MethodDeclaration | L515–566 | void Program.RunPersistentCellLabelChecks(System.Collections.Generic.List<object>) |
| Labels | LocalFunctionStatement | L531–536 | (int Cell, Rect Rect, string Text, bool Enabled, double Font)[] Labels() |
| GeometryJson | LocalFunctionStatement | L537–537 | string GeometryJson() |
| RunMeasurementBlinkChecks | MethodDeclaration | L567–624 | void Program.RunMeasurementBlinkChecks(System.Collections.Generic.List<object>) |
| Configure | LocalFunctionStatement | L575–576 | void Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>?) |
| Phase | LocalFunctionStatement | L578–578 | bool Phase() |
| Keys | LocalFunctionStatement | L579–579 | System.Collections.Generic.HashSet<string> Keys() |
| RunExpandedScatterMapChecks | MethodDeclaration | L626–657 | void Program.RunExpandedScatterMapChecks(System.Collections.Generic.List<object>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `CellOverview` · L14–35

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:14–35](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L14-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.CellOverview() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 19 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | RunScatterAxisChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | RunCellOverviewViewChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | RunExpandedScatterMapChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | RunOverviewPointerGestureChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | RunEmptyReviewMenuChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | RunMapKeyboardChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | RunPersistentCellLabelChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | RunMeasurementBlinkChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | e.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 31 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 31 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 31 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 31 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 31 | File.ReadAllBytes | unresolved | None |
| 31 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 32 | File.WriteAllText | unresolved | None |
| 32 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 32 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 33 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 34 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 16 | local-declaration | 지역 변수를 선언합니다: var observations=new List<object>(); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: observations=new List<object>() |
| 17 | try | 예외 처리 범위입니다: try |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunScatterAxisChecks(observations) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCellOverviewViewChecks(observations) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunExpandedScatterMapChecks(observations) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunOverviewPointerGestureChecks(observations) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunEmptyReviewMenuChecks() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMapKeyboardChecks() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunPersistentCellLabelChecks(observations) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMeasurementBlinkChecks(observations) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("celloverview_unexpected_exception",false,e.ToString()) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.ToString() |
| 29 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 30 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"}; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file))) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,file)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,file) |
| 31 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-cell-overview-results.json") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-cell-overview-results.json"),JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual… |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual source-linked WPF View/Map/Scatter and current themes; synthetic immuta… |
| 33 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Cell overview UI: {Checks.Count-_failures}/{Checks.Count}") |
| 34 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellOverview"]
 N0["L17 try"]
 M -->|포함| N0
 N1["L29 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunScatterAxisChecks` · L36–82

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:36–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L36-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunScatterAxisChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 41 | new CManualInspectionScatterControl | resolved | Drilling.UI.Views.CManualInspectionScatterControl.CManualInspectionScatterControl() · Drilling.UI/Views/CManualInspectionScatterControl.cs:134 |
| 42 | new Window | unresolved | None |
| 43 | new List<CManualInspectionSelectionEventArgs> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.List() |
| 43 | events.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Add(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 44 | scatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 44 | window.Show | unresolved | None |
| 44 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Math.Abs | resolved | double System.Math.Abs(double) |
| 46 | Math.Abs | resolved | double System.Math.Abs(double) |
| 47 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | hits.Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 48 | hits.Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 48 | hits.Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 49 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Math.Abs | candidate | OverloadResolutionFailure |
| 50 | scatter.SetFixedHalfRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedHalfRange(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:184 |
| 51 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Invoke | candidate | OverloadResolutionFailure |
| 52 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Field<List<(string Key,Point Point)>>(scatter,"_hits").Select(h=>h.Key).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 53 | Field<List<(string Key,Point Point)>>(scatter,"_hits").Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Select<(string Key, Point Point), string>(System.Func<(string Key, Point Point), string>) |
| 53 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | scatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 55 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | scatter.ResetView | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() · Drilling.UI/Views/CManualInspectionScatterControl.cs:203 |
| 57 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | scatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 58 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Field<Rect> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new Point | unresolved | None |
| 62 | X | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Y | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | scatter.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionScatterControl.cs:239 |
| 62 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Math.Abs | resolved | double System.Math.Abs(double) |
| 63 | X | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Math.Abs | resolved | double System.Math.Abs(double) |
| 63 | Y | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Math.Abs | resolved | double System.Math.Abs(double) |
| 64 | scatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 64 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | scatter.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionScatterControl.cs:239 |
| 67 | scatter.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionScatterControl.cs:239 |
| 67 | new Point | unresolved | None |
| 68 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | scatter.SetFixedHalfRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedHalfRange(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:184 |
| 72 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | scatter.ResetView | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() · Drilling.UI/Views/CManualInspectionScatterControl.cs:203 |
| 74 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 75 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Render | candidate | OverloadResolutionFailure |
| 75 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 76 | scatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 76 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | scatter.ResetView | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() · Drilling.UI/Views/CManualInspectionScatterControl.cs:203 |
| 76 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 77 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | scatter.Configure | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.Configure(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, bool, double, double, string, string?, string, string, string) · Drilling.UI/Views/CManualInspectionScatterControl.cs:150 |
| 78 | scatter.ResetView | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() · Drilling.UI/Views/CManualInspectionScatterControl.cs:203 |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 80 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 80 | points.Max | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Max<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, double>) |
| 80 | Math.Max | resolved | double System.Math.Max(double, double) |
| 80 | Math.Abs | resolved | double System.Math.Abs(double) |
| 80 | Math.Abs | resolved | double System.Math.Abs(double) |
| 81 | window.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | assignment | 값을 대상에 대입합니다: IsMasked=false |
| 38 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 38 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 38 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 38 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(4) |
| 38 | local-declaration | 지역 변수를 선언합니다: var seed=Snapshot(4).Points[1] with{IsMasked=false,IsProxy=false,Source="MEASURED",WorkingJudge="OK",HasAppliedOffset=false}; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: seed=Snapshot(4).Points[1] with{IsMasked=false,IsProxy=false,Source="MEASURED",WorkingJudge="OK",HasAppliedOffset=false} |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At("small-X",.00002,0) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At("small-Y",0,-.00003) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At("center",0,0) |
| 40 | local-declaration | 지역 변수를 선언합니다: var points=new[]{At("small-X",.00002,0),At("small-Y",0,-.00003),At("center",0,0)}; |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: points=new[]{At("small-X",.00002,0),At("small-Y",0,-.00003),At("center",0,0)} |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionScatterControl() |
| 41 | local-declaration | 지역 변수를 선언합니다: var original=JsonSerializer.Serialize(points); |
| 41 | local-declaration | 지역 변수를 선언합니다: var scatter=new CManualInspectionScatterControl(); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: original=JsonSerializer.Serialize(points) |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: scatter=new CManualInspectionScatterControl() |
| 42 | assignment | 값을 대상에 대입합니다: Width=680 |
| 42 | assignment | 값을 대상에 대입합니다: Height=470 |
| 42 | assignment | 값을 대상에 대입합니다: Content=scatter |
| 42 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 42 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 42 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 42 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 42 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=680,Height=470,Content=scatter,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 42 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=680,Height=470,Content=scatter,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=680,Height=470,Content=scatter,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CManualInspectionSelectionEventArgs>() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: events.Add(e) |
| 43 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: scatter.SelectionRequested+=(_,e)=>events.Add(e) |
| 43 | local-declaration | 지역 변수를 선언합니다: var events=new List<CManualInspectionSelectionEventArgs>(); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: events=new List<CManualInspectionSelectionEventArgs>() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.Configure(points,[],false,5,10,"") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_auto_small_errors_are_not_forced_to_tolerance_or_5um_floor",scatter.IsAutoScale && scatter.MaxXUm>.00003 && scatter.MaxXUm<.001) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_auto_axes_are_equal_origin_symmetric",Math.Abs(scatter.MinXUm+scatter.MaxXUm)<1e-15 && Math.Abs(scatter.MinYUm+scatter.MaxYUm)<1e-15 && scatter.MinXUm==scatter.MinYUm && scatter.MaxXUm==scatter.MaxYUm) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(scatter.MinXUm+scatter.MaxXUm) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(scatter.MinYUm+scatter.MaxYUm) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 47 | local-declaration | 지역 변수를 선언합니다: var hits=Field<List<(string Key,Point Point)>>(scatter,"_hits"); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: hits=Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hits.Single(p=>p.Key=="center") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hits.Single(p=>p.Key=="small-X") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: hits.Single(p=>p.Key=="small-Y") |
| 48 | local-declaration | 지역 변수를 선언합니다: var origin=hits.Single(p=>p.Key=="center").Point; |
| 48 | local-declaration | 지역 변수를 선언합니다: var xhit=hits.Single(p=>p.Key=="small-X").Point; |
| 48 | local-declaration | 지역 변수를 선언합니다: var yhit=hits.Single(p=>p.Key=="small-Y").Point; |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: origin=hits.Single(p=>p.Key=="center").Point |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: xhit=hits.Single(p=>p.Key=="small-X").Point |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: yhit=hits.Single(p=>p.Key=="small-Y").Point |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_small_errors_use_same_x_y_pixel_scale",Math.Abs((xhit.X-origin.X)/.00002-(yhit.Y-origin.Y)/.00003)<1e-5) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs((xhit.X-origin.X)/.00002-(yhit.Y-origin.Y)/.00003) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetFixedHalfRange(.00001) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_scale_change_drops_stale_pixel_hits_before_next_render",!(bool)Invoke(scatter,"SelectHit",xhit,false)!&&events.Count==0) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"SelectHit",xhit,false) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_fixed_range_clips_hits_but_keeps_population_statistics",!scatter.IsAutoScale && scatter.Metrics.Count==3 && Field<List<(string Key,Point Point)>>(scatter,"_hits").Select(h=>h.Key).SequenceEqual(["center"])) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits").Select(h=>h.Key).SequenceEqual(["center"]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits").Select(h=>h.Key) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_fixed_one_value_sets_both_symmetric_axes",scatter.MinXUm==-.00001&&scatter.MaxXUm==.00001&&scatter.MinYUm==-.00001&&scatter.MaxYUm==.00001) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At("large",120,-90) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At("zero",0,0) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.Configure(outlier,[],false,5,5,"") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 55 | local-declaration | 지역 변수를 선언합니다: var outlier=new[]{At("large",120,-90),At("zero",0,0)}; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: outlier=new[]{At("large",120,-90),At("zero",0,0)} |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_fixed_range_does_not_jump_after_population_changes",!scatter.IsAutoScale&&scatter.MaxXUm==.00001&&scatter.Metrics.Count==2) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ResetView() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_fit_returns_to_auto_and_current_population",scatter.IsAutoScale&&scatter.MaxXUm>=120&&scatter.MaxXUm<150&&scatter.Zoom==1) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.Configure(points,[],false,5,5,"") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_auto_follows_smaller_population",scatter.IsAutoScale&&scatter.MaxXUm<.001) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Rect>(scatter,"_plotBounds") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(plot.Left+plot.Width*.75,plot.Top+plot.Height*.25) |
| 59 | local-declaration | 지역 변수를 선언합니다: var plot=Field<Rect>(scatter,"_plotBounds"); |
| 59 | local-declaration | 지역 변수를 선언합니다: var at=new Point(plot.Left+plot.Width*.75,plot.Top+plot.Height*.25); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: plot=Field<Rect>(scatter,"_plotBounds") |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: at=new Point(plot.Left+plot.Width*.75,plot.Top+plot.Height*.25) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: X() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Y() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ZoomAt(2,at) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 62 | local-declaration | 지역 변수를 선언합니다: var beforeX=X(); |
| 62 | local-declaration | 지역 변수를 선언합니다: var beforeY=Y(); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: beforeX=X() |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: beforeY=Y() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_cursor_centered_zoom_preserves_under_cursor_value",Math.Abs(X()-beforeX)<1e-15&&Math.Abs(Y()-beforeY)<1e-15&&!scatter.IsAutoScale&&Math.Abs(scatter.Zoom-2)<1e-12) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(X()-beforeX) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: X() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(Y()-beforeY) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Y() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(scatter.Zoom-2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.Configure(points,["center"],false,5,5,"") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | local-declaration | 지역 변수를 선언합니다: var range=(scatter.MinXUm,scatter.MaxXUm,scatter.MinYUm,scatter.MaxYUm); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: range=(scatter.MinXUm,scatter.MaxXUm,scatter.MinYUm,scatter.MaxYUm) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_selection_refresh_retains_fixed_zoom",range==(scatter.MinXUm,scatter.MaxXUm,scatter.MinYUm,scatter.MaxYUm)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ZoomAt(factor,at) |
| 66 | foreach | 컬렉션 요소를 순회합니다: foreach (var factor in new[]{double.NaN,double.PositiveInfinity,0,-1}) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ZoomAt(2,new Point(double.NaN,0)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(double.NaN,0) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_invalid_zoom_cannot_corrupt_view_or_population",range==(scatter.MinXUm,scatter.MaxXUm,scatter.MinYUm,scatter.MaxYUm)&&scatter.Metrics.Count==3) |
| 69 | foreach | 컬렉션 요소를 순회합니다: foreach (var invalid in new[]{0d,-1,double.NaN,double.PositiveInfinity}) |
| 71 | assignment | 값을 대상에 대입합니다: rejected=true |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetFixedHalfRange(invalid) |
| 71 | catch | 지정 예외를 처리합니다: catch (ArgumentOutOfRangeException) |
| 71 | local-declaration | 지역 변수를 선언합니다: var rejected=false; |
| 71 | try | 예외 처리 범위입니다: try |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: rejected=false |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_invalid_fixed_half_range_rejected_"+invalid,rejected&&range==(scatter.MinXUm,scatter.MaxXUm,scatter.MinYUm,scatter.MaxYUm)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ResetView() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_reset_does_not_select_or_send_work",events.Count==0&&JsonSerializer.Serialize(points)==original) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(scatter,"scatter-small-auto-"+theme.ToLowerInvariant()+".png") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 75 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.Configure([At("allzero",0,0)],[],false,5,5,"") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At("allzero",0,0) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ResetView() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_all_zero_auto_range_is_finite_and_nonzero",scatter.IsAutoScale&&double.IsFinite(scatter.MaxXUm)&&scatter.MaxXUm>0&&Field<List<(string Key,Point Point)>>(scatter,"_hits").Count==1) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(scatter.MaxXUm) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.Configure([],[],false,5,5,"empty") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ResetView() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_empty_population_has_no_stale_hits",scatter.Metrics.Count==0&&Field<List<(string Key,Point Point)>>(scatter,"_hits").Count==0&&double.IsFinite(scatter.MaxXUm)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(scatter.MaxXUm) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="small-error-axis",maximumErrorUm=.00003,actualAutoHalfRange=points.Max(p=>Math.Max(Math.Abs(p.MeasurementXUm!.Value),Math.Abs(p.MeasurementYUm!.Value)))*1.12}) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Max(p=>Math.Max(Math.Abs(p.MeasurementXUm!.Value),Math.Abs(p.MeasurementYUm!.Value))) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(Math.Abs(p.MeasurementXUm!.Value),Math.Abs(p.MeasurementYUm!.Value)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.MeasurementXUm!.Value) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(p.MeasurementYUm!.Value) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunScatterAxisChecks"]
 N0["L66 foreach"]
 M -->|포함| N0
 N1["L69 foreach"]
 M -->|포함| N1
 N2["L71 catch"]
 N1 -->|포함| N2
 N3["L71 try"]
 N1 -->|포함| N3
 N4["L75 foreach"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `At` · L39–39

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiPoint At(string, double, double) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiPoint |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | assignment | 값을 대상에 대입합니다: Key=key |
| 39 | assignment | 값을 대상에 대입합니다: WorkingXUm=x |
| 39 | assignment | 값을 대상에 대입합니다: WorkingYUm=y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `X` · L60–60

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double X() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Y` · L61–61

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Y() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunCellOverviewViewChecks` · L83–241

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:83–241](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L83-L241)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunCellOverviewViewChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 85 | OverviewSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 86 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 86 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 87 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 87 | descriptions.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 88 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | new Window | unresolved | None |
| 90 | window.Show | unresolved | None |
| 90 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | view.FindName | unresolved | None |
| 90 | view.FindName | unresolved | None |
| 94 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | state.Points.GroupBy(p=>p.CellNo).ToDictionary | candidate | OverloadResolutionFailure |
| 97 | state.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<int, Drilling.UI.Views.CManualInspectionUiPoint>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.GroupBy<Drilling.UI.Views.CManualInspectionUiPoint, int>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 97 | new Point | unresolved | None |
| 97 | g.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Average<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 97 | g.Average | resolved | double System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Average<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int>) |
| 98 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | slots.Values.All | candidate | OverloadResolutionFailure |
| 100 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | view.FindName | unresolved | None |
| 106 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | DragCell | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 116 | state.Points.Where(p=>p.CellNo==3).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 116 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 117 | DragCell | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | selected.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 118 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 119 | Invoke | candidate | OverloadResolutionFailure |
| 119 | HeaderAt | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 121 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 121 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | DragCell | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | state.Points.Where(p=>p.CellNo==10).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 123 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 123 | selected.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 124 | selected.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 124 | DragCell | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 125 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 126 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 126 | new Vector | unresolved | None |
| 126 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Invoke | candidate | OverloadResolutionFailure |
| 127 | HeaderAt | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First | resolved | (int CellNo, Rect Header, Rect AllCells) System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.First<(int CellNo, Rect Header, Rect AllCells)>(System.Func<(int CellNo, Rect Header, Rect AllCells), bool>) |
| 129 | Field<List<(int CellNo,Rect Header,Rect AllCells)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Invoke | candidate | OverloadResolutionFailure |
| 130 | new Point | unresolved | None |
| 130 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | selected.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 132 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 132 | new Vector | unresolved | None |
| 132 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 134 | Invoke | candidate | OverloadResolutionFailure |
| 134 | new RoutedEventArgs | unresolved | None |
| 134 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Slots(map).All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>>.All<System.Collections.Generic.KeyValuePair<string, Rect>>(System.Func<System.Collections.Generic.KeyValuePair<string, Rect>, bool>) |
| 136 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | Render | candidate | OverloadResolutionFailure |
| 138 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 141 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:336 |
| 141 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | Slots(map).Values.All | candidate | OverloadResolutionFailure |
| 142 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | view.FindName | unresolved | None |
| 143 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | RenderAtScale | candidate | OverloadResolutionFailure |
| 143 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 145 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 146 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 147 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 148 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 148 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | ((Button)view.FindName("ScatterCellsButton")).RaiseEvent | unresolved | None |
| 149 | view.FindName | unresolved | None |
| 149 | new RoutedEventArgs | unresolved | None |
| 149 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Field<HashSet<int>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | scope.SetEquals | resolved | bool System.Collections.Generic.HashSet<int>.SetEquals(System.Collections.Generic.IEnumerable<int>) |
| 152 | view.FindName | unresolved | None |
| 152 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | Field<List<(string Key,Point Point)>>(scatter,"_hits").Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 153 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | Invoke | candidate | OverloadResolutionFailure |
| 154 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 157 | scope.SetEquals | resolved | bool System.Collections.Generic.HashSet<int>.SetEquals(System.Collections.Generic.IEnumerable<int>) |
| 158 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 158 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Field<List<(string Key,Point Point)>>(scatter,"_hits").Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 159 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Invoke | candidate | OverloadResolutionFailure |
| 159 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 161 | Field<List<(string Key,Point Point)>>(scatter,"_hits").Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 161 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | Invoke | candidate | OverloadResolutionFailure |
| 161 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 162 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 164 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | Field<List<(string Key,Point Point)>>(scatter,"_hits").Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 165 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | Invoke | candidate | OverloadResolutionFailure |
| 165 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | ((Button)view.FindName("ScatterHeadButton")).RaiseEvent | unresolved | None |
| 166 | view.FindName | unresolved | None |
| 166 | new RoutedEventArgs | unresolved | None |
| 166 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 168 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 169 | ((Button)view.FindName("ScatterCellsButton")).RaiseEvent | unresolved | None |
| 169 | view.FindName | unresolved | None |
| 169 | new RoutedEventArgs | unresolved | None |
| 169 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 170 | Field<List<(string Key,Point Point)>>(scatter,"_hits").Single | resolved | (string Key, Point Point) System.Collections.Generic.IEnumerable<(string Key, Point Point)>.Single<(string Key, Point Point)>(System.Func<(string Key, Point Point), bool>) |
| 170 | Field<List<(string Key,Point Point)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 170 | Invoke | candidate | OverloadResolutionFailure |
| 170 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Invoke | candidate | OverloadResolutionFailure |
| 171 | new Point | unresolved | None |
| 171 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 173 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 174 | view.FindName | unresolved | None |
| 174 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 176 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 176 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | scope.SetEquals | resolved | bool System.Collections.Generic.HashSet<int>.SetEquals(System.Collections.Generic.IEnumerable<int>) |
| 177 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | scope.SetEquals | resolved | bool System.Collections.Generic.HashSet<int>.SetEquals(System.Collections.Generic.IEnumerable<int>) |
| 180 | Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<CheckBox>().ToArray | resolved | CheckBox[] System.Collections.Generic.IEnumerable<CheckBox>.ToArray<CheckBox>() |
| 180 | Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<CheckBox> | resolved | System.Collections.Generic.IEnumerable<CheckBox> System.Collections.IEnumerable.OfType<CheckBox>() |
| 180 | Descendants | candidate | OverloadResolutionFailure |
| 180 | view.FindName | unresolved | None |
| 181 | checkBoxes.Single | resolved | CheckBox System.Collections.Generic.IEnumerable<CheckBox>.Single<CheckBox>(System.Func<CheckBox, bool>) |
| 181 | c.Content.ToString | unresolved | None |
| 181 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 182 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | scope.SetEquals | resolved | bool System.Collections.Generic.HashSet<int>.SetEquals(System.Collections.Generic.IEnumerable<int>) |
| 184 | Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<Button>().Single(b=>b.Content.ToString()!.Contains("따라가기")).RaiseEvent | unresolved | None |
| 184 | Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<Button>().Single | resolved | Button System.Collections.Generic.IEnumerable<Button>.Single<Button>(System.Func<Button, bool>) |
| 184 | Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<Button> | resolved | System.Collections.Generic.IEnumerable<Button> System.Collections.IEnumerable.OfType<Button>() |
| 184 | Descendants | candidate | OverloadResolutionFailure |
| 184 | view.FindName | unresolved | None |
| 184 | b.Content.ToString()!.Contains | unresolved | None |
| 184 | b.Content.ToString | unresolved | None |
| 184 | new RoutedEventArgs | unresolved | None |
| 184 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | scope.SetEquals | resolved | bool System.Collections.Generic.HashSet<int>.SetEquals(System.Collections.Generic.IEnumerable<int>) |
| 186 | Invoke | candidate | OverloadResolutionFailure |
| 186 | new RoutedEventArgs | unresolved | None |
| 186 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 187 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 188 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 189 | view.FindName | unresolved | None |
| 189 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | view.FindName | unresolved | None |
| 190 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 192 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 192 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 193 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 193 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 194 | view.FindName | unresolved | None |
| 194 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | ((TextBlock)view.FindName("MessageText")).Text.Contains | unresolved | None |
| 195 | view.FindName | unresolved | None |
| 196 | view.FindName | unresolved | None |
| 196 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 196 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | Render | candidate | OverloadResolutionFailure |
| 198 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 199 | view.FindName | unresolved | None |
| 199 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 200 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 200 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 200 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 200 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 200 | new Vector | unresolved | None |
| 201 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 201 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 201 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | view.FindName | unresolved | None |
| 202 | view.FindName | unresolved | None |
| 202 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | view.FindName | unresolved | None |
| 203 | view.FindName | unresolved | None |
| 203 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 204 | scatter.SetFixedHalfRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedHalfRange(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:184 |
| 204 | scatter.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionScatterControl.cs:239 |
| 204 | new Point | unresolved | None |
| 207 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 208 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 210 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 210 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 210 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 210 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 210 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | Invoke | candidate | OverloadResolutionFailure |
| 211 | new RoutedEventArgs | unresolved | None |
| 211 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 211 | new Vector | unresolved | None |
| 211 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | scatter.ResetView | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() · Drilling.UI/Views/CManualInspectionScatterControl.cs:203 |
| 212 | view.FindName | unresolved | None |
| 212 | view.FindName | unresolved | None |
| 212 | Refresh | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | view.FindName | unresolved | None |
| 213 | view.FindName | unresolved | None |
| 213 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | Invoke | candidate | OverloadResolutionFailure |
| 214 | new RoutedEventArgs | unresolved | None |
| 214 | view.FindName | unresolved | None |
| 215 | menu.Items.OfType<MenuItem>().ToArray | unresolved | None |
| 215 | menu.Items.OfType<MenuItem> | unresolved | None |
| 216 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 216 | items.Count | unresolved | None |
| 216 | i.Header.ToString()!.Contains | unresolved | None |
| 216 | i.Header.ToString | unresolved | None |
| 216 | items.Count | unresolved | None |
| 216 | i.Header.ToString()!.Contains | unresolved | None |
| 216 | i.Header.ToString | unresolved | None |
| 216 | i.Header.ToString()!.Contains | unresolved | None |
| 216 | i.Header.ToString | unresolved | None |
| 216 | items.All | unresolved | None |
| 216 | i.Header.ToString()!.Contains | unresolved | None |
| 216 | i.Header.ToString | unresolved | None |
| 216 | i.Header.ToString()!.Contains | unresolved | None |
| 216 | i.Header.ToString | unresolved | None |
| 216 | i.Header.ToString()!.Contains | unresolved | None |
| 216 | i.Header.ToString | unresolved | None |
| 217 | descriptions.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 219 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 219 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 219 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 219 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | descriptions.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 223 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Field<HashSet<string>>(view,"_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 223 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 224 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 224 | Math.Abs | resolved | double System.Math.Abs(double) |
| 224 | new Vector | unresolved | None |
| 224 | Math.Abs | resolved | double System.Math.Abs(double) |
| 225 | Test | candidate | OverloadResolutionFailure |
| 225 | view.FindName | unresolved | None |
| 225 | view.FindName | unresolved | None |
| 225 | view.FindName | unresolved | None |
| 225 | view.FindName | unresolved | None |
| 226 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | fake.Calls.Select(c=>c.Action).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>.SequenceEqual<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>) |
| 226 | fake.Calls.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION> System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Select<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request), Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>(System.Func<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request), Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION>) |
| 226 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 227 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 227 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | Invoke | candidate | OverloadResolutionFailure |
| 228 | new RoutedEventArgs | unresolved | None |
| 228 | view.FindName | unresolved | None |
| 228 | menu.Items.OfType<MenuItem>().ToArray | unresolved | None |
| 228 | menu.Items.OfType<MenuItem> | unresolved | None |
| 229 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 229 | items.Where(i=>!i.Header.ToString()!.Contains("내보내기")).All | unresolved | None |
| 229 | items.Where | unresolved | None |
| 229 | i.Header.ToString()!.Contains | unresolved | None |
| 229 | i.Header.ToString | unresolved | None |
| 229 | items.Where(i=>i.Header.ToString()!.Contains("내보내기")).All | unresolved | None |
| 229 | items.Where | unresolved | None |
| 229 | i.Header.ToString()!.Contains | unresolved | None |
| 229 | i.Header.ToString | unresolved | None |
| 232 | ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 232 | ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 232 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 232 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 233 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 233 | ((TextBlock)view.FindName("MessageText")).Text.Contains | unresolved | None |
| 233 | view.FindName | unresolved | None |
| 234 | new CManualInspectionUiCellLayout | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:32 |
| 234 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 234 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 234 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 234 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 235 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 235 | state.CellLayouts.Append(metadataCell).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 235 | state.CellLayouts.Append | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Append<Drilling.UI.Views.CManualInspectionUiCellLayout>(Drilling.UI.Views.CManualInspectionUiCellLayout) |
| 235 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 235 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 236 | Invoke | candidate | OverloadResolutionFailure |
| 236 | HeaderAt | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 236 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 237 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 237 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 237 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 237 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 238 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 239 | window.Close | unresolved | None |
| 240 | RunRotatedCellChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverviewSnapshot() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 85 | local-declaration | 지역 변수를 선언합니다: var state=OverviewSnapshot(); |
| 85 | local-declaration | 지역 변수를 선언합니다: var serialized=JsonSerializer.Serialize(state.Points); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: state=OverviewSnapshot() |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: serialized=JsonSerializer.Serialize(state.Points) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 86 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 86 | local-declaration | 지역 변수를 선언합니다: var descriptions=new List<string>(); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: descriptions=new List<string>() |
| 87 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 87 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,text,_)=>{descriptions.Add(text);return true;} |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,text,_)=>{descriptions.Add(text);return true;}} |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: descriptions.Add(text) |
| 87 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,text,_)=>{descriptions.Add(text);return true;}}; |
| 87 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,text,_)=>{descriptions.Add(text);return true;}} |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 89 | assignment | 값을 대상에 대입합니다: Width=1120 |
| 89 | assignment | 값을 대상에 대입합니다: Height=560 |
| 89 | assignment | 값을 대상에 대입합니다: Content=view |
| 89 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 89 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 89 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 89 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 89 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 89 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 90 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 90 | local-declaration | 지역 변수를 선언합니다: var scatter=(CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: scatter=(CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_preserves_first_cell_landing",Field<int>(view,"_cell")==state.Points[0].CellNo) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(0) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_all_cells_scope_is_available",Field<int>(view,"_cell")==0 && Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all").Count==state.Points.Count) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.GroupBy(p=>p.CellNo).ToDictionary(g=>g.Key,g=>new Point(g.Average(p=>slots[p.Key].X+slots[p.Key].Width/2),g.Average(p=>slots[p.Key].Y+slots[p.Key].Height/2))) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.GroupBy(p=>p.CellNo) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(g.Average(p=>slots[p.Key].X+slots[p.Key].Width/2),g.Average(p=>slots[p.Key].Y+slots[p.Key].Height/2)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Average(p=>slots[p.Key].X+slots[p.Key].Width/2) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Average(p=>slots[p.Key].Y+slots[p.Key].Height/2) |
| 97 | local-declaration | 지역 변수를 선언합니다: var slots=Slots(map); |
| 97 | local-declaration | 지역 변수를 선언합니다: var centres=state.Points.GroupBy(p=>p.CellNo).ToDictionary(g=>g.Key,g=>new Point(g.Average(p=>slots[p.Key].X+slots[p.Key].Width/2),g.Average(p=>slots[p.Key].Y+slots[p.Key].Height/2))); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: slots=Slots(map) |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: centres=state.Points.GroupBy(p=>p.CellNo).ToDictionary(g=>g.Key,g=>new Point(g.Average(p=>slots[p.Key].X+slots[p.Key].Width/2),g.Average(p=>slots[p.Key].Y+slots[p.Key].Height/2))) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_uses_recipe_position_instead_of_cell_number_order",centres[3].X<centres[10].X && centres[8].X<centres[22].X && centres[3].Y<centres[8].Y && centres[10].Y<centres[22].Y) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_all_slots_fit_viewport",slots.Count==state.Points.Count && slots.Values.All(r=>r.Left>=-.1&&r.Top>=-.1&&r.Right<=map.ActualWidth+.1&&r.Bottom<=map.ActualHeight+.1)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: slots.Values.All(r=>r.Left>=-.1&&r.Top>=-.1&&r.Right<=map.ActualWidth+.1&&r.Bottom<=map.ActualHeight+.1) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_map_preserves_map_first_compact_space",map.ActualWidth>=1000&&map.ActualHeight>=360&&((ScrollViewer)view.FindName("WorkspaceScroll")).ScrollableHeight<=1) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view,"_selected") |
| 106 | local-declaration | 지역 변수를 선언합니다: var selected=Field<HashSet<string>>(view,"_selected"); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: selected=Field<HashSet<string>>(view,"_selected") |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DragCell(3) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ctrl_cell_drag_selects_whole_cell_without_navigation_or_work",Field<int>(view,"_cell")==0&&selected.SetEquals(state.Points.Where(p=>p.CellNo==3).Select(p=>p.Key))&&fake.Calls.Count==0) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals(state.Points.Where(p=>p.CellNo==3).Select(p=>p.Key)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==3).Select(p=>p.Key) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==3) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DragCell(8) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ctrl_cell_drag_combines_multiple_cells",selected.Count==32&&selected.All(k=>state.Points.Single(p=>p.Key==k).CellNo is 3 or 8)) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.All(k=>state.Points.Single(p=>p.Key==k).CellNo is 3 or 8) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(p=>p.Key==k) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"ActivateCellHeader",HeaderAt(3),true) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeaderAt(3) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ctrl_cell_header_navigates_without_toggling_existing_measurement_selection",Field<int>(view,"_cell")==3&&selected.Count==32&&fake.Calls.Count==0) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(0) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(p=>p.CellNo==10) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([c10.Key],c10.Key,true)) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([c10.Key],c10.Key,true) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 121 | local-declaration | 지역 변수를 선언합니다: var c10=state.Points.First(p=>p.CellNo==10); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: c10=state.Points.First(p=>p.CellNo==10) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DragCell(10) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ctrl_partially_selected_cell_drag_adds_remainder_instead_of_xor",selected.Count==48&&state.Points.Where(p=>p.CellNo==10).All(p=>selected.Contains(p.Key))) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==10).All(p=>selected.Contains(p.Key)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==10) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Contains(p.Key) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.ToHashSet() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DragCell(22) |
| 124 | local-declaration | 지역 변수를 선언합니다: var beforeDisabled=selected.ToHashSet(); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: beforeDisabled=selected.ToHashSet() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("disabled_cell_drag_does_not_select_masked_targets",selected.SetEquals(beforeDisabled)&&Field<int>(view,"_cell")==0&&fake.Calls.Count==0) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals(beforeDisabled) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 126 | assignment | 값을 대상에 대입합니다: Version=902 |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=902}) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(1.7,new Vector(29,-11)) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(29,-11) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"ActivateCellHeader",HeaderAt(10),false) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeaderAt(10) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("normal_cell_header_hit_is_correct_after_zoom_pan",Field<int>(view,"_cell")==10&&fake.Calls.Count==0) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First(h=>!h.AllCells.IsEmpty) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders") |
| 129 | local-declaration | 지역 변수를 선언합니다: var allRect=Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First(h=>!h.AllCells.IsEmpty).AllCells; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: allRect=Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First(h=>!h.AllCells.IsEmpty).AllCells |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"ActivateCellHeader",new Point(allRect.Left+allRect.Width/2,allRect.Top+allRect.Height/2),false) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(allRect.Left+allRect.Width/2,allRect.Top+allRect.Height/2) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("single_cell_header_all_cells_button_restores_overview",Field<int>(view,"_cell")==0&&Slots(map).Count==state.Points.Count) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.ToHashSet() |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(2,new Vector(17,-8)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(17,-8) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"TryResetOnDoubleClick",2) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 132 | local-declaration | 지역 변수를 선언합니다: var selectedBeforeFit=selected.ToHashSet(); |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: selectedBeforeFit=selected.ToHashSet() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_double_fit_preserves_selection_and_never_dispatches_work",map.Zoom==1&&map.Pan==default&&selected.SetEquals(selectedBeforeFit)&&fake.Calls.Count==0) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals(selectedBeforeFit) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ClearSelection_Click",view,new RoutedEventArgs()) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_judge","NG") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 135 | local-declaration | 지역 변수를 선언합니다: var before=Slots(map); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: before=Slots(map) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_judge_filter_preserves_real_cell_geometry",Slots(map).All(p=>before[p.Key]==p.Value)&&Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_visible").Count<state.Points.Count) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).All(p=>before[p.Key]==p.Value) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_visible") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_judge","ALL") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"cell-overview-"+theme.ToLowerInvariant()+"-compact.png") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 138 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 139 | foreach | 컬렉션 요소를 순회합니다: foreach (var layout in new[]{(W:1480d,H:900d,Scale:1d,Name:"wide"),(W:1400/1.25,H:900/1.25,Scale:1.25,Name:"dpi125"),(W:1400/1.5,H:900/1.5,Scale:1.5,Name:"dpi150")}) |
| 141 | assignment | 값을 대상에 대입합니다: window.Width=layout.W |
| 141 | assignment | 값을 대상에 대입합니다: window.Height=layout.H |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_scaled_view_has_every_slot_and_no_default_scroll_"+layout.Name,Slots(map).Count==state.Points.Count&&Slots(map).Values.All(r=>r.Left>=-.1&&r.Top>=-.1&&r.Right<=map.ActualWidth+.1&&r.Bottom<=map.ActualHeigh… |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).Values.All(r=>r.Left>=-.1&&r.Top>=-.1&&r.Right<=map.ActualWidth+.1&&r.Bottom<=map.ActualHeight+.1) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RenderAtScale(view,"cell-overview-"+theme.ToLowerInvariant()+"-"+layout.Name+".png",layout.Scale) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 143 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 145 | assignment | 값을 대상에 대입합니다: window.Width=1480 |
| 145 | assignment | 값을 대상에 대입합니다: window.Height=1000 |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(10) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_navigation_enters_single_cell_without_device_request",Field<int>(view,"_cell")==10&&Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all").All(p=>p.CellNo==10)&&fake.Calls.Count==0) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all").All(p=>p.CellNo==10) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all") |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(p=>p.CellNo==3&&!p.IsMasked) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(p=>p.CellNo==8&&!p.IsMasked) |
| 147 | local-declaration | 지역 변수를 선언합니다: var first=state.Points.First(p=>p.CellNo==3&&!p.IsMasked); |
| 147 | local-declaration | 지역 변수를 선언합니다: var other=state.Points.First(p=>p.CellNo==8&&!p.IsMasked); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: first=state.Points.First(p=>p.CellNo==3&&!p.IsMasked) |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: other=state.Points.First(p=>p.CellNo==8&&!p.IsMasked) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("ScatterCellsButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterCellsButton") |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<int>>(view,"_scatterCells") |
| 150 | local-declaration | 지역 변수를 선언합니다: var scope=Field<HashSet<int>>(view,"_scatterCells"); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: scope=Field<HashSet<int>>(view,"_scatterCells") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("selected_cells_scatter_initially_follows_selected_points_cells",Field<bool>(view,"_scatterFollowSelection")&&scope.SetEquals([3,8])&&scatter.Metrics.Total==32) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_scatterFollowSelection") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scope.SetEquals([3,8]) |
| 152 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded=true |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 153 | local-declaration | 지역 변수를 선언합니다: var scatterHit=Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key).Point; |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: scatterHit=Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key).Point |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"SelectHit",scatterHit,false) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_first_click_can_temporarily_focus_one_cell",selected.Count==1&&scatter.Metrics.Total==16) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"TryResetOnDoubleClick",2) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_double_fit_restores_original_multi_cell_selection_and_population",selected.SetEquals([first.Key,other.Key])&&scope.SetEquals([3,8])&&scatter.Metrics.Total==32&&scatter.IsAutoScale&&scatter.Zoom==1&&fake.Cal… |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([first.Key,other.Key]) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scope.SetEquals([3,8]) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([first.Key,other.Key],null,clearFocus:true)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key,other.Key],null,clearFocus:true) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 159 | assignment | 값을 대상에 대입합니다: scatterHit=Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key).Point |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"SelectHit",scatterHit,false) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"TryResetOnDoubleClick",2) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_double_fit_preserves_explicit_null_focus",Field<string?>(view,"_focusKey") is null&&selected.SetEquals([first.Key,other.Key])&&scatter.Metrics.Total==32) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_focusKey") |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([first.Key,other.Key]) |
| 161 | assignment | 값을 대상에 대입합니다: scatterHit=Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key).Point |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"SelectHit",scatterHit,false) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 162 | assignment | 값을 대상에 대입합니다: Version=fake.Snapshot.Version+1 |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=fake.Snapshot.Version+1}) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"TryResetOnDoubleClick",2) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_double_fit_cannot_restore_old_selection_after_external_source_version",selected.Count==1&&scatter.Metrics.Total==16&&scatter.IsAutoScale) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key)) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 165 | assignment | 값을 대상에 대입합니다: scatterHit=Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key).Point |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"SelectHit",scatterHit,false) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("ScatterHeadButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterHeadButton") |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"TryResetOnDoubleClick",2) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_double_fit_cannot_restore_old_cells_after_manual_scope_change",Field<string>(view,"_scatterScope")=="HEAD"&&selected.Count==1&&scatter.IsAutoScale) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_scatterScope") |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key)) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("ScatterCellsButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterCellsButton") |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 170 | assignment | 값을 대상에 대입합니다: scatterHit=Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key).Point |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits").Single(h=>h.Key==first.Key) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(string Key,Point Point)>>(scatter,"_hits") |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"SelectHit",scatterHit,false) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"SelectHit",new Point(-100,-100),false) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(-100,-100) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(scatter,"TryResetOnDoubleClick",2) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("blank_scatter_double_fit_does_not_restore_a_stale_earlier_click",selected.Count==1&&scatter.Metrics.Total==16) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key)) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 174 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded=false |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(p=>p.CellNo==10&&!p.IsMasked) |
| 175 | local-declaration | 지역 변수를 선언합니다: var third=state.Points.First(p=>p.CellNo==10&&!p.IsMasked); |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: third=state.Points.First(p=>p.CellNo==10&&!p.IsMasked) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([third.Key],third.Key,true,true)) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([third.Key],third.Key,true,true) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("selected_cells_scatter_live_addition_uses_whole_cell_population",scope.SetEquals([3,8,10])&&scatter.Metrics.Total==48&&Field<HashSet<string>>(view,"_selected").Count==3) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scope.SetEquals([3,8,10]) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view,"_selected") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_judge","NG") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_head",2) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_query","unlikely-search") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("selected_cells_scatter_ignores_map_point_filters",scatter.Metrics.Total==48&&scope.SetEquals([3,8,10])) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scope.SetEquals([3,8,10]) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<CheckBox>().ToArray() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<CheckBox>() |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterScopeControls") |
| 180 | local-declaration | 지역 변수를 선언합니다: var checkBoxes=Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<CheckBox>().ToArray(); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: checkBoxes=Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<CheckBox>().ToArray() |
| 181 | assignment | 값을 대상에 대입합니다: checkBoxes.Single(c=>c.Content.ToString()=="C10").IsChecked=false |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checkBoxes.Single(c=>c.Content.ToString()=="C10") |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Content.ToString() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([third.Key],third.Key)) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([third.Key],third.Key) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("manual_cell_checkboxes_take_priority_over_point_selection",!Field<bool>(view,"_scatterFollowSelection")&&scope.SetEquals([3,8])&&scatter.Metrics.Total==32) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_scatterFollowSelection") |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scope.SetEquals([3,8]) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<Button>().Single(b=>b.Content.ToString()!.Contains("따라가기")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<Button>().Single(b=>b.Content.ToString()!.Contains("따라가기")) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")).OfType<Button>() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants((FrameworkElement)view.FindName("ScatterScopeControls")) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterScopeControls") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Content.ToString()!.Contains("따라가기") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Content.ToString() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("cell_follow_button_restores_selection_derived_scope",Field<bool>(view,"_scatterFollowSelection")&&scope.SetEquals([10])&&scatter.Metrics.Total==16) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_scatterFollowSelection") |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scope.SetEquals([10]) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ClearSelection_Click",view,new RoutedEventArgs()) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("empty_point_selection_does_not_fall_back_to_all_cells_scatter",scope.Count==0&&scatter.Metrics.Total==0) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key)) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key,other.Key],first.Key) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 189 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded=true |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 190 | assignment | 값을 대상에 대입합니다: ((TextBox)view.FindName("ScatterRangeInput")).Text="0.0002" |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterRangeInput") |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("ScatterRangeApplyButton") |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_range_UI_fixes_equal_symmetric_axes",!scatter.IsAutoScale&&scatter.MinXUm==-.0002&&scatter.MaxXUm==.0002&&scatter.MinYUm==-.0002&&scatter.MaxYUm==.0002) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("ScatterZoomInButton") |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_zoom_UI_changes_only_display",!scatter.IsAutoScale&&scatter.MaxXUm<.0002&&fake.Calls.Count==0) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("ScatterFitButton") |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_fit_UI_returns_to_auto_population",scatter.IsAutoScale&&scatter.Zoom==1&&scatter.Metrics.Total==32) |
| 194 | assignment | 값을 대상에 대입합니다: ((TextBox)view.FindName("ScatterRangeInput")).Text="NaN" |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterRangeInput") |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click("ScatterRangeApplyButton") |
| 194 | local-declaration | 지역 변수를 선언합니다: var prior=scatter.MaxXUm; |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: prior=scatter.MaxXUm |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_invalid_UI_range_retains_view_and_describes_error",scatter.MaxXUm==prior&&((TextBlock)view.FindName("MessageText")).Text.Contains("유한")) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("MessageText")).Text.Contains("유한") |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 196 | assignment | 값을 대상에 대입합니다: ((TextBox)view.FindName("ScatterRangeInput")).Text="0.0002" |
| 196 | assignment | 값을 대상에 대입합니다: Version=fake.Snapshot.Version+1 |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterRangeInput") |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_query","") |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_judge","ALL") |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_head",0) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(0) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=fake.Snapshot.Version+1}) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_remains_recipe_geometry_while_scatter_is_open",Field<int>(view,"_cell")==0&&Field<bool>(map,"_showCellOverview")&&Field<bool>(map,"_hasRecipeLayout")) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_showCellOverview") |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_hasRecipeLayout") |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"cell-selected-scatter-"+theme.ToLowerInvariant()+".png") |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 198 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 199 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded=false |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(3) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([first.Key],first.Key)) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([first.Key],first.Key) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(1.7,new Vector(31,-19)) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(31,-19) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_query","C3") |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_sort","error") |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 202 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("WorkInfoSection")).IsExpanded=true |
| 202 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=true |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkInfoSection") |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 203 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded=true |
| 203 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("PointDetailsSection")).IsExpanded=true |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointDetailsSection") |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.SetFixedHalfRange(.0007) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ZoomAt(1.25,new Point(scatter.ActualWidth/2,scatter.ActualHeight/2)) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(scatter.ActualWidth/2,scatter.ActualHeight/2) |
| 204 | local-declaration | 지역 변수를 선언합니다: var nativeRange=(scatter.MinXUm,scatter.MaxXUm,scatter.MinYUm,scatter.MaxYUm); |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: nativeRange=(scatter.MinXUm,scatter.MaxXUm,scatter.MinYUm,scatter.MaxYUm) |
| 205 | assignment | 값을 대상에 대입합니다: fake.OnExecute=(action,_)=> { if(action==EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile)fake.Replace(state with{Version=state.Version+1,CanReturnToPreviousWorkspace=true,SourcePath="synthetic-file.csv"}); else if(action==EN_MANUAL_ |
| 207 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 207 | assignment | 값을 대상에 대입합니다: CanReturnToPreviousWorkspace=true |
| 207 | assignment | 값을 대상에 대입합니다: SourcePath="synthetic-file.csv" |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=state.Version+1,CanReturnToPreviousWorkspace=true,SourcePath="synthetic-file.csv"}) |
| 207 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile) |
| 208 | assignment | 값을 대상에 대입합니다: Version=state.Version+2 |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=state.Version+2}) |
| 208 | else | 앞 조건이 거짓인 경로입니다: else |
| 208 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace) |
| 210 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter().GetResult() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version}) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version} |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(10) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ClearSelection_Click",view,new RoutedEventArgs()) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(3,new Vector(-22,43)) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-22,43) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_query","") |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_sort","shot") |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.ResetView() |
| 212 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("WorkInfoSection")).IsExpanded=false |
| 212 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=false |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkInfoSection") |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 213 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded=false |
| 213 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("PointDetailsSection")).IsExpanded=false |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointDetailsSection") |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Files_Click",view,new RoutedEventArgs()) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 214 | local-declaration | 지역 변수를 선언합니다: var menu=((Button)view.FindName("FilesButton")).ContextMenu!; |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: menu=((Button)view.FindName("FilesButton")).ContextMenu! |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().ToArray() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 215 | local-declaration | 지역 변수를 선언합니다: var items=menu.Items.OfType<MenuItem>().ToArray(); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: items=menu.Items.OfType<MenuItem>().ToArray() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("file_menu_exposes_only_integrated_import_and_current_offset_csv",items.Length==2&&items.Count(i=>i.Header.ToString()!.Contains("통합 Offset 파일 가져오기"))==1&&items.Count(i=>i.Header.ToString()!.Contains("내보내기")&&i.Heade… |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Count(i=>i.Header.ToString()!.Contains("통합 Offset 파일 가져오기")) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("통합 Offset 파일 가져오기") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Count(i=>i.Header.ToString()!.Contains("내보내기")&&i.Header.ToString()!.Contains("CSV")) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("내보내기") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("CSV") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.All(i=>!i.Header.ToString()!.Contains("세션")&&!i.Header.ToString()!.Contains("최근")&&!i.Header.ToString()!.Contains("돌아가기")) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("세션") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("최근") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("돌아가기") |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 217 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,text,_)=>{descriptions.Add(text);return false;} |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: descriptions.Add(text) |
| 217 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 219 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter().GetResult() |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter() |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version}) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version} |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("file_return_is_immediate_without_confirmation",fake.Calls.Count==2&&!fake.Snapshot.CanReturnToPreviousWorkspace&&Field<int>(view,"_cell")==3&&descriptions.Count==0) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 221 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,text,_)=>{descriptions.Add(text);return true;} |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: descriptions.Add(text) |
| 221 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 222 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("return_restores_native_cell_selection_filters_and_color",Field<int>(view,"_cell")==3&&Field<HashSet<string>>(view,"_selected").SetEquals([first.Key])&&Field<string>(view,"_query")=="C3"&&Field<string>(view,"_sort")… |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view,"_selected").SetEquals([first.Key]) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view,"_selected") |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_query") |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_sort") |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("return_restores_native_map_zoom_pan_and_scatter_fixed_axes",Math.Abs(map.Zoom-1.7)<1e-12&&map.Pan==new Vector(31,-19)&&!scatter.IsAutoScale&&Math.Abs(scatter.Zoom-1.25)<1e-12&&nativeRange==(scatter.MinXUm,scatter.M… |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Zoom-1.7) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(31,-19) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(scatter.Zoom-1.25) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("return_restores_native_panel_fold_state",((Expander)view.FindName("WorkInfoSection")).IsExpanded&&((Expander)view.FindName("InspectorSection")).IsExpanded&&((Expander)view.FindName("CorrectionSection")).IsExpanded&… |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkInfoSection") |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointDetailsSection") |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("file_return_dispatch_never_performs_implicit_move_measure_or_apply",fake.Calls.Select(c=>c.Action).SequenceEqual([EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspa… |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Select(c=>c.Action).SequenceEqual([EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace]) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Select(c=>c.Action) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 227 | assignment | 값을 대상에 대입합니다: Version=fake.Snapshot.Version+1 |
| 227 | assignment | 값을 대상에 대입합니다: HasIncomplete=true |
| 227 | assignment | 값을 대상에 대입합니다: CanReturnToPreviousWorkspace=true |
| 227 | assignment | 값을 대상에 대입합니다: RemainingCount=1 |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=fake.Snapshot.Version+1,HasIncomplete=true,CanReturnToPreviousWorkspace=true,RemainingCount=1}) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 228 | assignment | 값을 대상에 대입합니다: menu=((Button)view.FindName("FilesButton")).ContextMenu! |
| 228 | assignment | 값을 대상에 대입합니다: items=menu.Items.OfType<MenuItem>().ToArray() |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Files_Click",view,new RoutedEventArgs()) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().ToArray() |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 229 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("incomplete_measurement_disables_file_replacement_and_return_but_keeps_exports",items.Where(i=>!i.Header.ToString()!.Contains("내보내기")).All(i=>!i.IsEnabled)&&items.Where(i=>i.Header.ToString()!.Contains("내보내기")).All(… |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Where(i=>!i.Header.ToString()!.Contains("내보내기")).All(i=>!i.IsEnabled) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Where(i=>!i.Header.ToString()!.Contains("내보내기")) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("내보내기") |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Where(i=>i.Header.ToString()!.Contains("내보내기")).All(i=>i.IsEnabled) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: items.Where(i=>i.Header.ToString()!.Contains("내보내기")) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("내보내기") |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 230 | local-declaration | 지역 변수를 선언합니다: var calls=fake.Calls.Count; |
| 230 | variable-initializer | 변수의 초기값을 지정합니다: calls=fake.Calls.Count |
| 231 | foreach | 컬렉션 요소를 순회합니다: foreach (var action in new[]{EN_MANUAL_INSPECTION_UI_ACTION.LoadResultFile,EN_MANUAL_INSPECTION_UI_ACTION.ReturnToPreviousWorkspace}) |
| 232 | assignment | 값을 대상에 대입합니다: ExpectedVersion=fake.Snapshot.Version |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter().GetResult() |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version})!).GetAwaiter() |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",action,new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version}) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=fake.Snapshot.Version} |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("incomplete_file_actions_are_rejected_by_common_ui_gate",fake.Calls.Count==calls&&((TextBlock)view.FindName("MessageText")).Text.Contains("잔여")) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("MessageText")).Text.Contains("잔여") |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 234 | assignment | 값을 대상에 대입합니다: CellNo=99 |
| 234 | assignment | 값을 대상에 대입합니다: Enabled=false |
| 234 | assignment | 값을 대상에 대입합니다: BoundaryMm=[new(600,780),new(750,780),new(750,910),new(600,910)] |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCellLayout{CellNo=99,Enabled=false,BoundaryMm=[new(600,780),new(750,780),new(750,910),new(600,910)]} |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(600,780) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(750,780) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(750,910) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(600,910) |
| 234 | local-declaration | 지역 변수를 선언합니다: var metadataCell=new CManualInspectionUiCellLayout{CellNo=99,Enabled=false,BoundaryMm=[new(600,780),new(750,780),new(750,910),new(600,910)]}; |
| 234 | variable-initializer | 변수의 초기값을 지정합니다: metadataCell=new CManualInspectionUiCellLayout{CellNo=99,Enabled=false,BoundaryMm=[new(600,780),new(750,780),new(750,910),new(600,910)]} |
| 235 | assignment | 값을 대상에 대입합니다: Version=906 |
| 235 | assignment | 값을 대상에 대입합니다: CellLayouts=state.CellLayouts.Append(metadataCell).ToArray() |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=906,CellLayouts=state.CellLayouts.Append(metadataCell).ToArray()}) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.CellLayouts.Append(metadataCell).ToArray() |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.CellLayouts.Append(metadataCell) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(0) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"ActivateCellHeader",HeaderAt(99),false) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HeaderAt(99) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("geometry_only_disabled_cell_is_navigable_as_empty_view",Field<int>(view,"_cell")==99&&Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all").Count==0&&Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_visibl… |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all") |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_visible") |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="overview-layout",mapWidth=map.ActualWidth,mapHeight=map.ActualHeight,cells=state.CellLayouts.Count,points=state.Points.Count,centres}) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRotatedCellChecks(state,observations) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCellOverviewViewChecks"]
 N0["L138 foreach"]
 M -->|포함| N0
 N1["L139 foreach"]
 M -->|포함| N1
 N2["L143 foreach"]
 N1 -->|포함| N2
 N3["L198 foreach"]
 M -->|포함| N3
 N4["L207 if"]
 M -->|포함| N4
 N5["L208 else"]
 N4 -->|포함| N5
 N6["L208 if"]
 N4 -->|포함| N6
 N7["L231 foreach"]
 M -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Refresh` · L91–91

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Refresh() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 91 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Choose` · L92–92

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Choose(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",cell) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Click` · L93–93

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Click(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 93 | ((Button)view.FindName(name)).RaiseEvent | unresolved | None |
| 93 | view.FindName | unresolved | None |
| 93 | new RoutedEventArgs | unresolved | None |
| 93 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName(name)).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `HeaderAt` · L101–105

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:101–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L101-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point HeaderAt(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 103 | Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").Single | resolved | (int CellNo, Rect Header, Rect AllCells) System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.Single<(int CellNo, Rect Header, Rect AllCells)>(System.Func<(int CellNo, Rect Header, Rect AllCells), bool>) |
| 103 | Field<List<(int CellNo,Rect Header,Rect AllCells)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").Single(h=>h.CellNo==cell) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders") |
| 103 | local-declaration | 지역 변수를 선언합니다: var rect=Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").Single(h=>h.CellNo==cell).Header; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: rect=Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").Single(h=>h.CellNo==cell).Header |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new((rect.Left+rect.Width/2)*map.Zoom+map.Pan.X,(rect.Top+rect.Height/2)*map.Zoom+map.Pan.Y) |
| 104 | return | 호출자에게 값 또는 제어를 반환합니다: return new((rect.Left+rect.Width/2)*map.Zoom+map.Pan.X,(rect.Top+rect.Height/2)*map.Zoom+map.Pan.Y); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `DragCell` · L107–114

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:107–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L107-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void DragCell(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 109 | state.Points.Where(p=>p.CellNo==cell).Select(p=>Slots(map)[p.Key]).Aggregate | candidate | OverloadResolutionFailure |
| 109 | state.Points.Where(p=>p.CellNo==cell).Select | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Rect>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Rect>) |
| 109 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 109 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Invoke | candidate | OverloadResolutionFailure |
| 111 | Screen | candidate | OverloadResolutionFailure |
| 112 | Invoke | candidate | OverloadResolutionFailure |
| 112 | Screen | candidate | OverloadResolutionFailure |
| 113 | Invoke | candidate | OverloadResolutionFailure |
| 113 | Screen | candidate | OverloadResolutionFailure |
| 113 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==cell).Select(p=>Slots(map)[p.Key]).Aggregate(Rect.Union) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==cell).Select(p=>Slots(map)[p.Key]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==cell) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 109 | local-declaration | 지역 변수를 선언합니다: var bounds=state.Points.Where(p=>p.CellNo==cell).Select(p=>Slots(map)[p.Key]).Aggregate(Rect.Union); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: bounds=state.Points.Where(p=>p.CellNo==cell).Select(p=>Slots(map)[p.Key]).Aggregate(Rect.Union) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",Screen(bounds.TopLeft),ModifierKeys.Control,1) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(bounds.TopLeft) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"UpdatePointerGesture",Screen(bounds.BottomRight)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(bounds.BottomRight) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"CompletePointerGesture",Screen(bounds.BottomRight)) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(bounds.BottomRight) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Screen` · L110–110

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Screen(Point) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | Point | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.X*map.Zoom+map.Pan.X,p.Y*map.Zoom+map.Pan.Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunRotatedCellChecks` · L242–258

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:242–258](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L242-L258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunRotatedCellChecks(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 244 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 245 | new | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:32 |
| 245 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 245 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 245 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 245 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 246 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:192 |
| 247 | new Window | unresolved | None |
| 248 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 248 | window.Show | unresolved | None |
| 248 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 249 | Field<Dictionary<string,Point[]>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 249 | new Point | unresolved | None |
| 249 | polygon.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 249 | polygon.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 250 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 250 | Math.Abs | candidate | OverloadResolutionFailure |
| 250 | Math.Abs | candidate | OverloadResolutionFailure |
| 251 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 251 | Invoke | candidate | OverloadResolutionFailure |
| 252 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 252 | new Point | unresolved | None |
| 253 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 253 | Invoke | candidate | OverloadResolutionFailure |
| 254 | polygon.ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 255 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 255 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 255 | Field<Dictionary<string,Point[]>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 256 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 256 | Math.Sign | candidate | OverloadResolutionFailure |
| 256 | Math.Sign | candidate | OverloadResolutionFailure |
| 256 | Math.Sign | candidate | OverloadResolutionFailure |
| 256 | Math.Sign | candidate | OverloadResolutionFailure |
| 257 | Render | candidate | OverloadResolutionFailure |
| 257 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 257 | window.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 244 | assignment | 값을 대상에 대입합니다: Key="ROTATED" |
| 244 | assignment | 값을 대상에 대입합니다: CellNo=90 |
| 244 | assignment | 값을 대상에 대입합니다: Row=0 |
| 244 | assignment | 값을 대상에 대입합니다: Column=0 |
| 244 | assignment | 값을 대상에 대입합니다: IsMasked=false |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First() |
| 244 | local-declaration | 지역 변수를 선언합니다: var point=state.Points.First() with{Key="ROTATED",CellNo=90,Row=0,Column=0,IsMasked=false}; |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: point=state.Points.First() with{Key="ROTATED",CellNo=90,Row=0,Column=0,IsMasked=false} |
| 245 | assignment | 값을 대상에 대입합니다: Points=[point] |
| 245 | assignment | 값을 대상에 대입합니다: GlassWidthMm=0 |
| 245 | assignment | 값을 대상에 대입합니다: GlassHeightMm=0 |
| 245 | assignment | 값을 대상에 대입합니다: CellLayouts=[new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]}] |
| 245 | assignment | 값을 대상에 대입합니다: CellNo=90 |
| 245 | assignment | 값을 대상에 대입합니다: BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)] |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]} |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(300,120) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(240,420) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-60,300) |
| 245 | local-declaration | 지역 변수를 선언합니다: var rotated=state with{Points=[point],GlassWidthMm=0,GlassHeightMm=0,CellLayouts=[new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]}]}; |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: rotated=state with{Points=[point],GlassWidthMm=0,GlassHeightMm=0,CellLayouts=[new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]}]} |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 246 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested+=(_,_)=>requests++ |
| 246 | local-declaration | 지역 변수를 선언합니다: var map=new CManualInspectionMapControl(); |
| 246 | local-declaration | 지역 변수를 선언합니다: var requests=0; |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: map=new CManualInspectionMapControl() |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: requests=0 |
| 247 | assignment | 값을 대상에 대입합니다: Width=700 |
| 247 | assignment | 값을 대상에 대입합니다: Height=500 |
| 247 | assignment | 값을 대상에 대입합니다: Content=map |
| 247 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 247 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 247 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 247 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 247 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=700,Height=500,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 247 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=700,Height=500,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=700,Height=500,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(rotated,rotated.Points,rotated.Points,[],null,null,"applied","rotated",showCellOverview:true) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Dictionary<string,Point[]>>(map,"_overviewPolygons") |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(polygon.Average(p=>p.X),polygon.Average(p=>p.Y)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.Average(p=>p.X) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.Average(p=>p.Y) |
| 249 | local-declaration | 지역 변수를 선언합니다: var polygons=Field<Dictionary<string,Point[]>>(map,"_overviewPolygons"); |
| 249 | local-declaration | 지역 변수를 선언합니다: var polygon=polygons[point.Key]; |
| 249 | local-declaration | 지역 변수를 선언합니다: var centre=new Point(polygon.Average(p=>p.X),polygon.Average(p=>p.Y)); |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: polygons=Field<Dictionary<string,Point[]>>(map,"_overviewPolygons") |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: polygon=polygons[point.Key] |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: centre=new Point(polygon.Average(p=>p.X),polygon.Average(p=>p.Y)) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("rotated_cell_uses_affine_polygon_instead_of_axis_aligned_fill",Math.Abs(polygon[1].Y-polygon[0].Y)>10&&Math.Abs(polygon[3].X-polygon[0].X)>10) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[1].Y-polygon[0].Y) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(polygon[3].X-polygon[0].X) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("rotated_cell_hit_finds_real_polygon_center",((CManualInspectionUiPoint?)Invoke(map,"Hit",centre))?.Key==point.Key) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"Hit",centre) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left+1,bounds.Top+1) |
| 252 | local-declaration | 지역 변수를 선언합니다: var bounds=Slots(map)[point.Key]; |
| 252 | local-declaration | 지역 변수를 선언합니다: var outside=new Point(bounds.Left+1,bounds.Top+1); |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: bounds=Slots(map)[point.Key] |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: outside=new Point(bounds.Left+1,bounds.Top+1) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("rotated_cell_bbox_corner_does_not_hit_outside_polygon",Invoke(map,"Hit",outside) is null) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"Hit",outside) |
| 254 | assignment | 값을 대상에 대입합니다: Version=rotated.Version+1 |
| 254 | assignment | 값을 대상에 대입합니다: CellLayoutYDown=false |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.ToArray() |
| 254 | local-declaration | 지역 변수를 선언합니다: var old=polygon.ToArray(); |
| 254 | local-declaration | 지역 변수를 선언합니다: var flipped=rotated with{Version=rotated.Version+1,CellLayoutYDown=false}; |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: old=polygon.ToArray() |
| 254 | variable-initializer | 변수의 초기값을 지정합니다: flipped=rotated with{Version=rotated.Version+1,CellLayoutYDown=false} |
| 255 | assignment | 값을 대상에 대입합니다: polygon=Field<Dictionary<string,Point[]>>(map,"_overviewPolygons")[point.Key] |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(flipped,flipped.Points,flipped.Points,[],null,null,"applied","rotated-flip",showCellOverview:true) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Dictionary<string,Point[]>>(map,"_overviewPolygons") |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("recipe_y_direction_metadata_flips_only_vertical_orientation",Math.Sign(old[1].Y-old[0].Y)==-Math.Sign(polygon[1].Y-polygon[0].Y)&&Math.Sign(old[1].X-old[0].X)==Math.Sign(polygon[1].X-polygon[0].X)&&requests==0) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(old[1].Y-old[0].Y) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(polygon[1].Y-polygon[0].Y) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(old[1].X-old[0].X) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sign(polygon[1].X-polygon[0].X) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(map,"cell-rotated-y-up.png") |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="rotated-recipe-cell",boundary=rotated.CellLayouts[0].BoundaryMm,pointCount=rotated.Points.Count}) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OverviewSnapshot` · L259–268

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:259–268](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L259-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.OverviewSnapshot() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 262 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 263 | cells.SelectMany(cell=>Enumerable.Range(0,16).Select(i=>seed with{Key=$"C{cell.Cell}/H{i%2+1}/S{i+1}/B11",CellNo=cell.Cell,HeadNo=i%2+1,ShotNo=i+1,Row=i/4,Column=i%4, DesignXmm=cell.X+cell.W*(i%4+.5)/4,DesignYmm=cell.Y+cell.H*(i/4+.5)/4,IsMasked=!cell.Enabled,IsProxy=false,Source="MEASURED",ReferenceKey="",WorkingJudge=i%5==0?"NG":"OK", WorkingXUm=… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 263 | cells.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<(int Cell, double X, double Y, double W, double H, bool Enabled)>.SelectMany<(int Cell, double X, double Y, double W, double H, bool Enabled), Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<(int Cell, double X, double Y, double W, double H, bool Enabled), System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>>) |
| 263 | Enumerable.Range(0,16).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 263 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 266 | new | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 267 | cells.Select(cell=>new CManualInspectionUiCellLayout{CellNo=cell.Cell,Enabled=cell.Enabled,BoundaryMm=[new(cell.X,cell.Y),new(cell.X+cell.W,cell.Y),new(cell.X+cell.W,cell.Y+cell.H),new(cell.X,cell.Y+cell.H)]}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 267 | cells.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<(int Cell, double X, double Y, double W, double H, bool Enabled)>.Select<(int Cell, double X, double Y, double W, double H, bool Enabled), Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<(int Cell, double X, double Y, double W, double H, bool Enabled), Drilling.UI.Views.CManualInspectionUiCellLayout>) |
| 267 | new CManualInspectionUiCellLayout | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:32 |
| 267 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 267 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 267 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 267 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | local-declaration | 지역 변수를 선언합니다: (int Cell,double X,double Y,double W,double H,bool Enabled)[] cells=[(3,100,150,400,550,true),(10,800,150,450,550,true),(8,100,950,400,700,true),(22,800,950,450,700,false)]; |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: cells=[(3,100,150,400,550,true),(10,800,150,450,550,true),(8,100,950,400,700,true),(22,800,950,450,700,false)] |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(4) |
| 262 | local-declaration | 지역 변수를 선언합니다: var seed=Snapshot(4).Points[1]; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: seed=Snapshot(4).Points[1] |
| 263 | assignment | 값을 대상에 대입합니다: Key=$"C{cell.Cell}/H{i%2+1}/S{i+1}/B11" |
| 263 | assignment | 값을 대상에 대입합니다: CellNo=cell.Cell |
| 263 | assignment | 값을 대상에 대입합니다: HeadNo=i%2+1 |
| 263 | assignment | 값을 대상에 대입합니다: ShotNo=i+1 |
| 263 | assignment | 값을 대상에 대입합니다: Row=i/4 |
| 263 | assignment | 값을 대상에 대입합니다: Column=i%4 |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,16) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.SelectMany(cell=>Enumerable.Range(0,16).Select(i=>seed with{Key=$"C{cell.Cell}/H{i%2+1}/S{i+1}/B11",CellNo=cell.Cell,HeadNo=i%2+1,ShotNo=i+1,Row=i/4,Column=i%4, DesignXmm=cell.X+cell.W*(i%4+.5)/4,DesignYmm=cell.Y+c… |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.SelectMany(cell=>Enumerable.Range(0,16).Select(i=>seed with{Key=$"C{cell.Cell}/H{i%2+1}/S{i+1}/B11",CellNo=cell.Cell,HeadNo=i%2+1,ShotNo=i+1,Row=i/4,Column=i%4, DesignXmm=cell.X+cell.W*(i%4+.5)/4,DesignYmm=cell.Y+c… |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0,16).Select(i=>seed with{Key=$"C{cell.Cell}/H{i%2+1}/S{i+1}/B11",CellNo=cell.Cell,HeadNo=i%2+1,ShotNo=i+1,Row=i/4,Column=i%4, DesignXmm=cell.X+cell.W*(i%4+.5)/4,DesignYmm=cell.Y+cell.H*(i/4+.5)/4,IsMask… |
| 263 | local-declaration | 지역 변수를 선언합니다: var points=cells.SelectMany(cell=>Enumerable.Range(0,16).Select(i=>seed with{Key=$"C{cell.Cell}/H{i%2+1}/S{i+1}/B11",CellNo=cell.Cell,HeadNo=i%2+1,ShotNo=i+1,Row=i/4,Column=i%4, DesignXmm=cell.X+cell.W*(i%4+.5)/4,DesignYmm=cell.Y+ |
| 263 | variable-initializer | 변수의 초기값을 지정합니다: points=cells.SelectMany(cell=>Enumerable.Range(0,16).Select(i=>seed with{Key=$"C{cell.Cell}/H{i%2+1}/S{i+1}/B11",CellNo=cell.Cell,HeadNo=i%2+1,ShotNo=i+1,Row=i/4,Column=i%4, DesignXmm=cell.X+cell.W*(i%4+.5)/4,DesignYmm=cell.Y+cell |
| 264 | assignment | 값을 대상에 대입합니다: DesignXmm=cell.X+cell.W*(i%4+.5)/4 |
| 264 | assignment | 값을 대상에 대입합니다: DesignYmm=cell.Y+cell.H*(i/4+.5)/4 |
| 264 | assignment | 값을 대상에 대입합니다: IsMasked=!cell.Enabled |
| 264 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 264 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 264 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 264 | assignment | 값을 대상에 대입합니다: WorkingJudge=i%5==0?"NG":"OK" |
| 264 | conditional-expression | 조건에 따라 결과식을 선택합니다: i%5==0?"NG":"OK" |
| 265 | assignment | 값을 대상에 대입합니다: WorkingXUm=(i-8)*.00001 |
| 265 | assignment | 값을 대상에 대입합니다: WorkingYUm=(i%4-2)*.00002 |
| 265 | assignment | 값을 대상에 대입합니다: OriginalXUm=(i-8)*.00001 |
| 265 | assignment | 값을 대상에 대입합니다: OriginalYUm=(i%4-2)*.00002 |
| 265 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 265 | assignment | 값을 대상에 대입합니다: BaseXUm=i%4*7 |
| 265 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 266 | assignment | 값을 대상에 대입합니다: Version=901 |
| 266 | assignment | 값을 대상에 대입합니다: RecipeId="합성 Recipe 실제배치 계약 · 실물규격 아님" |
| 266 | assignment | 값을 대상에 대입합니다: RunId="QA-OVERVIEW" |
| 266 | assignment | 값을 대상에 대입합니다: ActiveRevisionId="QA-R" |
| 266 | assignment | 값을 대상에 대입합니다: GlassWidthMm=1400 |
| 266 | assignment | 값을 대상에 대입합니다: GlassHeightMm=1850 |
| 266 | assignment | 값을 대상에 대입합니다: CellLayoutYDown=true |
| 266 | assignment | 값을 대상에 대입합니다: Points=points |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Version=901,RecipeId="합성 Recipe 실제배치 계약 · 실물규격 아님",RunId="QA-OVERVIEW",ActiveRevisionId="QA-R",GlassWidthMm=1400,GlassHeightMm=1850,CellLayoutYDown=true,Points=points, CellLayouts=cells.Select(cell=>new CManualInsp… |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return new(){Version=901,RecipeId="합성 Recipe 실제배치 계약 · 실물규격 아님",RunId="QA-OVERVIEW",ActiveRevisionId="QA-R",GlassWidthMm=1400,GlassHeightMm=1850,CellLayoutYDown=true,Points=points, CellLayouts=cells.Select(cell=>new CManualInspect |
| 267 | assignment | 값을 대상에 대입합니다: CellLayouts=cells.Select(cell=>new CManualInspectionUiCellLayout{CellNo=cell.Cell,Enabled=cell.Enabled,BoundaryMm=[new(cell.X,cell.Y),new(cell.X+cell.W,cell.Y),new(cell.X+cell.W,cell.Y+cell.H),new(cell.X,cell.Y+cell.H)]}).ToArray( |
| 267 | assignment | 값을 대상에 대입합니다: CellNo=cell.Cell |
| 267 | assignment | 값을 대상에 대입합니다: Enabled=cell.Enabled |
| 267 | assignment | 값을 대상에 대입합니다: BoundaryMm=[new(cell.X,cell.Y),new(cell.X+cell.W,cell.Y),new(cell.X+cell.W,cell.Y+cell.H),new(cell.X,cell.Y+cell.H)] |
| 267 | assignment | 값을 대상에 대입합니다: Message="" |
| 267 | assignment | 값을 대상에 대입합니다: StatusText="합성 전체 Cell 배치 · 설비 실행 없음" |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(cell=>new CManualInspectionUiCellLayout{CellNo=cell.Cell,Enabled=cell.Enabled,BoundaryMm=[new(cell.X,cell.Y),new(cell.X+cell.W,cell.Y),new(cell.X+cell.W,cell.Y+cell.H),new(cell.X,cell.Y+cell.H)]}).ToArray() |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(cell=>new CManualInspectionUiCellLayout{CellNo=cell.Cell,Enabled=cell.Enabled,BoundaryMm=[new(cell.X,cell.Y),new(cell.X+cell.W,cell.Y),new(cell.X+cell.W,cell.Y+cell.H),new(cell.X,cell.Y+cell.H)]}) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCellLayout{CellNo=cell.Cell,Enabled=cell.Enabled,BoundaryMm=[new(cell.X,cell.Y),new(cell.X+cell.W,cell.Y),new(cell.X+cell.W,cell.Y+cell.H),new(cell.X,cell.Y+cell.H)]} |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(cell.X,cell.Y) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(cell.X+cell.W,cell.Y) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(cell.X+cell.W,cell.Y+cell.H) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(cell.X,cell.Y+cell.H) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunOverviewPointerGestureChecks` · L269–363

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:269–363](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L269-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunOverviewPointerGestureChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 271 | OverviewSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 271 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:192 |
| 272 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 272 | new List<CManualInspectionSelectionEventArgs> | resolved | System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.List() |
| 273 | navigation.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 273 | selection.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Add(Drilling.UI.Views.CManualInspectionSelectionEventArgs) |
| 274 | new Window | unresolved | None |
| 275 | window.Show | unresolved | None |
| 275 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 290 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 290 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 290 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 291 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 291 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 293 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | Click | candidate | OverloadResolutionFailure |
| 294 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 294 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 295 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Header | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Header | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 296 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 296 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 297 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 297 | Click | candidate | OverloadResolutionFailure |
| 297 | Header | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 298 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 298 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 300 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 300 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 300 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | Invoke | candidate | OverloadResolutionFailure |
| 302 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 302 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 302 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 303 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 303 | state.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 303 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 303 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 305 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 305 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 305 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 305 | Up | candidate | OverloadResolutionFailure |
| 305 | new Vector | unresolved | None |
| 306 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 306 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 307 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 307 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 307 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 307 | Up | candidate | OverloadResolutionFailure |
| 307 | new Vector | unresolved | None |
| 308 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 308 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 309 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 309 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 309 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 309 | Up | candidate | OverloadResolutionFailure |
| 309 | new Vector | unresolved | None |
| 310 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 311 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 311 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 311 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 311 | Invoke | candidate | OverloadResolutionFailure |
| 311 | new Vector | unresolved | None |
| 311 | Invoke | candidate | OverloadResolutionFailure |
| 311 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 312 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 313 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 313 | state.Points.Where(p=>p.CellNo==3).Select(p=>Slots(map)[p.Key]).Aggregate | candidate | OverloadResolutionFailure |
| 313 | state.Points.Where(p=>p.CellNo==3).Select | resolved | System.Collections.Generic.IEnumerable<Rect> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Rect>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Rect>) |
| 313 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 313 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 314 | Screen | candidate | OverloadResolutionFailure |
| 314 | Screen | candidate | OverloadResolutionFailure |
| 314 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 314 | Invoke | candidate | OverloadResolutionFailure |
| 314 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 314 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 315 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 316 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 316 | Down | candidate | OverloadResolutionFailure |
| 316 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 316 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 317 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 319 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 319 | Header | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 319 | Down | candidate | OverloadResolutionFailure |
| 319 | Invoke | candidate | OverloadResolutionFailure |
| 319 | new Vector | unresolved | None |
| 319 | Up | candidate | OverloadResolutionFailure |
| 319 | new Vector | unresolved | None |
| 320 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 320 | new Vector | unresolved | None |
| 321 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 321 | Header | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 321 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 321 | Up | candidate | OverloadResolutionFailure |
| 321 | new Vector | unresolved | None |
| 322 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 322 | new Vector | unresolved | None |
| 323 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 323 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 323 | Down | candidate | OverloadResolutionFailure |
| 323 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 324 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 325 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 325 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 325 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 325 | Invoke | candidate | OverloadResolutionFailure |
| 325 | new MouseEventArgs | unresolved | None |
| 325 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 326 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 326 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 326 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 327 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 327 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 327 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 328 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 328 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 328 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 328 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 328 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 329 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 329 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 330 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 330 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 330 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 330 | map.RaiseEvent | unresolved | None |
| 330 | new RoutedEventArgs | unresolved | None |
| 330 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 331 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 331 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 332 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 332 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 332 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 332 | map.TryCancelGesture | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() · Drilling.UI/Views/CManualInspectionMapControl.cs:359 |
| 332 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 333 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 333 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 334 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 334 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 334 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 334 | Invoke | candidate | OverloadResolutionFailure |
| 334 | new MouseButtonEventArgs | unresolved | None |
| 334 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 335 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 335 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 337 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 337 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 337 | new | unresolved | None |
| 338 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 339 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 339 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 339 | new | unresolved | None |
| 339 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 339 | new | unresolved | None |
| 340 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 340 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 342 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 342 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 342 | new Vector | unresolved | None |
| 342 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 342 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 342 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 343 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 343 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 344 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 344 | state.Points.Where(p=>p.CellNo==3).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 344 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 345 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 345 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 345 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 345 | new Vector | unresolved | None |
| 345 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 346 | Invoke | candidate | OverloadResolutionFailure |
| 346 | new Point | unresolved | None |
| 346 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 347 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 347 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 349 | new | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:32 |
| 349 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 349 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 349 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 349 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 350 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 350 | Field<List<(Rect Bounds,Rect Grid,string Title,string Extents)>>(map,"_frames").Single | resolved | (Rect Bounds, Rect Grid, string Title, string Extents) System.Collections.Generic.IEnumerable<(Rect Bounds, Rect Grid, string Title, string Extents)>.Single<(Rect Bounds, Rect Grid, string Title, string Extents)>() |
| 350 | Field<List<(Rect Bounds,Rect Grid,string Title,string Extents)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 351 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 351 | Screen | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 351 | new | unresolved | None |
| 352 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 352 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 352 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 354 | new | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:32 |
| 354 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 354 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 354 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 354 | new | resolved | Drilling.UI.Views.CManualInspectionUiLayoutVertex.CManualInspectionUiLayoutVertex(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:31 |
| 355 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 355 | Field<List<Point[]>>(map,"_overviewFrames").Single | resolved | Point[] System.Collections.Generic.IEnumerable<Point[]>.Single<Point[]>() |
| 355 | Field<List<Point[]>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 355 | new Point | unresolved | None |
| 355 | polygon.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 355 | polygon.Average | resolved | double System.Collections.Generic.IEnumerable<Point>.Average<Point>(System.Func<Point, int>) |
| 356 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 356 | Screen | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 356 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 356 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 357 | navigation.Clear | resolved | void System.Collections.Generic.List<int>.Clear() |
| 357 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 357 | Screen | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 357 | new | unresolved | None |
| 358 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 358 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 358 | Invoke | candidate | OverloadResolutionFailure |
| 359 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 359 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 359 | Click | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 359 | Screen | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 359 | new | unresolved | None |
| 360 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 360 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 360 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 361 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 362 | window.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverviewSnapshot() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 271 | local-declaration | 지역 변수를 선언합니다: var state=OverviewSnapshot(); |
| 271 | local-declaration | 지역 변수를 선언합니다: var map=new CManualInspectionMapControl(); |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: state=OverviewSnapshot() |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: map=new CManualInspectionMapControl() |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<CManualInspectionSelectionEventArgs>() |
| 272 | local-declaration | 지역 변수를 선언합니다: var navigation=new List<int>(); |
| 272 | local-declaration | 지역 변수를 선언합니다: var selection=new List<CManualInspectionSelectionEventArgs>(); |
| 272 | local-declaration | 지역 변수를 선언합니다: var work=0; |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: navigation=new List<int>() |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: selection=new List<CManualInspectionSelectionEventArgs>() |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: work=0 |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.Add(cell) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selection.Add(args) |
| 273 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.CellRequested+=(_,cell)=>navigation.Add(cell) |
| 273 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.SelectionRequested+=(_,args)=>selection.Add(args) |
| 273 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested+=(_,_)=>work++ |
| 274 | assignment | 값을 대상에 대입합니다: Width=900 |
| 274 | assignment | 값을 대상에 대입합니다: Height=700 |
| 274 | assignment | 값을 대상에 대입합니다: Content=map |
| 274 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 274 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 274 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 274 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 274 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=900,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 274 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=900,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 274 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=900,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(p=>p.CellNo==3&&p.Row==2&&p.Column==2) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 290 | local-declaration | 지역 변수를 선언합니다: var target=state.Points.First(p=>p.CellNo==3&&p.Row==2&&p.Column==2); |
| 290 | local-declaration | 지역 변수를 선언합니다: var at=Centre(target.Key); |
| 290 | variable-initializer | 변수의 초기값을 지정합니다: target=state.Points.First(p=>p.CellNo==3&&p.Row==2&&p.Column==2) |
| 290 | variable-initializer | 변수의 초기값을 지정합니다: at=Centre(target.Key) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_point_press_defers_navigation_until_release",navigation.Count==0&&selection.Count==0) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_point_single_click_opens_cell_instead_of_selecting_measurement",navigation.SequenceEqual([3])&&selection.Count==0&&work==0) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 293 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(at,ModifierKeys.Control) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_ctrl_point_click_also_opens_cell_without_measurement_selection",navigation.SequenceEqual([3])&&selection.Count==0&&work==0) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(Header(3)) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header(3) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_header_press_can_still_become_drag",navigation.Count==0) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(Header(3)) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header(3) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_header_release_opens_cell_once",navigation.SequenceEqual([3])&&selection.Count==0) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(Header(3),ModifierKeys.Control) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header(3) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_ctrl_header_click_opens_cell_without_whole_cell_toggle",navigation.SequenceEqual([3])&&selection.Count==0) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 300 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state,[state.Points.First(p=>p.CellNo==10)]) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(p=>p.CellNo==10) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_filtered_slot_is_not_a_measurement_hit",Invoke(map,"Hit",at) is null) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"Hit",at) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(at) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_filtered_blank_inside_cell_still_navigates",navigation.SequenceEqual([3])&&selection.Count==0) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.First(p=>p.CellNo==22&&p.Row==2&&p.Column==2) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(Centre(masked.Key)) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(masked.Key) |
| 303 | local-declaration | 지역 변수를 선언합니다: var masked=state.Points.First(p=>p.CellNo==22&&p.Row==2&&p.Column==2); |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: masked=state.Points.First(p=>p.CellNo==22&&p.Row==2&&p.Column==2) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_masked_point_opens_its_cell_without_selecting_or_work",navigation.SequenceEqual([22])&&selection.Count==0&&work==0) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([22]) |
| 305 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at+new Vector(2,1)) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(2,1) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_small_pointer_jitter_remains_cell_click",navigation.SequenceEqual([3])&&selection.Count==0) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 307 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at+new Vector(4,0)) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(4,0) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_four_dip_inclusive_jitter_remains_click",navigation.SequenceEqual([3])&&selection.Count==0) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 309 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at+new Vector(5,0)) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(5,0) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_drag_threshold_prevents_navigation_even_without_move_event",navigation.Count==0&&selection.Count==1) |
| 311 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"UpdatePointerGesture",at+new Vector(20,20)) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(20,20) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"UpdatePointerGesture",at) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_drag_returned_to_origin_does_not_become_click",navigation.Count==0&&selection.Count==1) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==3).Select(p=>Slots(map)[p.Key]).Aggregate(Rect.Union) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==3).Select(p=>Slots(map)[p.Key]) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==3) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 313 | local-declaration | 지역 변수를 선언합니다: var cellRect=state.Points.Where(p=>p.CellNo==3).Select(p=>Slots(map)[p.Key]).Aggregate(Rect.Union); |
| 313 | variable-initializer | 변수의 초기값을 지정합니다: cellRect=state.Points.Where(p=>p.CellNo==3).Select(p=>Slots(map)[p.Key]).Aggregate(Rect.Union) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(cellRect.TopLeft) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(cellRect.BottomRight) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(dragStart) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"UpdatePointerGesture",dragEnd) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(dragEnd) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 314 | local-declaration | 지역 변수를 선언합니다: var dragStart=Screen(cellRect.TopLeft); |
| 314 | local-declaration | 지역 변수를 선언합니다: var dragEnd=Screen(cellRect.BottomRight); |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: dragStart=Screen(cellRect.TopLeft) |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: dragEnd=Screen(cellRect.BottomRight) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_header_started_drag_selects_cell_points_without_entering",navigation.Count==0&&selection.Count==1&&selection[0].Keys.Count==16&&!selection[0].Additive) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(dragStart,ModifierKeys.Control) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(dragEnd) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_ctrl_drag_preserves_additive_multi_selection",navigation.Count==0&&selection.Count==1&&selection[0].Keys.Count==16&&selection[0].Additive&&!selection[0].Toggle) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header(3) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(panStart,ModifierKeys.Alt) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"UpdatePointerGesture",panStart+new Vector(35,19)) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(35,19) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(panStart+new Vector(35,19)) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(35,19) |
| 319 | local-declaration | 지역 변수를 선언합니다: var panStart=Header(3); |
| 319 | variable-initializer | 변수의 초기값을 지정합니다: panStart=Header(3) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_alt_drag_on_header_pans_without_entering_or_selecting",navigation.Count==0&&selection.Count==0&&map.Pan==new Vector(35,19)) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(35,19) |
| 321 | assignment | 값을 대상에 대입합니다: map.IsPanTool=true |
| 321 | assignment | 값을 대상에 대입합니다: panStart=Header(3) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Header(3) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(panStart) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(panStart+new Vector(-13,17)) |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-13,17) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_pan_tool_has_priority_over_cell_click",navigation.Count==0&&selection.Count==0&&map.Pan==new Vector(-13,17)) |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-13,17) |
| 323 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at,ModifierKeys.Alt) |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_alt_click_does_not_navigate",navigation.Count==0&&selection.Count==0) |
| 325 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"OnLostMouseCapture",new MouseEventArgs(Mouse.PrimaryDevice,1)) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MouseEventArgs(Mouse.PrimaryDevice,1) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_capture_loss_discards_pending_navigation",navigation.Count==0&&selection.Count==0&&!Field<bool>(map,"_gesture")&&Private(map,"_overviewClickCell") is null) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_gesture") |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map,"_overviewClickCell") |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(at) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_new_click_after_capture_loss_can_navigate",navigation.SequenceEqual([3])&&selection.Count==0) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 328 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 328 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(state with{Version=state.Version+1},state.Points,state.Points,[],null,null,"level","pointer-regression",true) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_source_refresh_cancels_pending_cell_click",navigation.Count==0&&selection.Count==0&&!Field<bool>(map,"_gesture")) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_gesture") |
| 330 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RaiseEvent(new RoutedEventArgs(FrameworkElement.UnloadedEvent)) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(FrameworkElement.UnloadedEvent) |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_unload_discards_pending_navigation",navigation.Count==0&&selection.Count==0&&!Field<bool>(map,"_gesture")) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_gesture") |
| 332 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.TryCancelGesture() |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_escape_cancel_discards_pending_navigation",navigation.Count==0&&selection.Count==0&&!Field<bool>(map,"_gesture")) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_gesture") |
| 334 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"OnMouseRightButtonDown",new MouseButtonEventArgs(Mouse.PrimaryDevice,1,MouseButton.Right)) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new MouseButtonEventArgs(Mouse.PrimaryDevice,1,MouseButton.Right) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_right_press_cannot_complete_a_pending_left_navigation",navigation.Count==0&&!Field<bool>(map,"_gesture")&&work==0) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_gesture") |
| 336 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen=false |
| 336 | if | 조건에 따라 분기합니다: if (map.ContextMenu is not null) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(new(-10,-10)) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-10,-10) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_outside_cell_click_does_not_select_or_navigate",navigation.Count==0&&selection.Count==0) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(new(double.NaN,0)) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(double.NaN,0) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(new(1,1)) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,1) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_invalid_pointer_cannot_create_navigation",navigation.Count==0&&selection.Count==0&&!Field<bool>(map,"_gesture")) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_gesture") |
| 342 | assignment | 값을 대상에 대입합니다: at=Centre(target.Key) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(1.7,new Vector(29,-11)) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(29,-11) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre(target.Key) |
| 342 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(at) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_body_navigation_uses_zoom_pan_transform",navigation.SequenceEqual([3])&&selection.Count==0) |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 344 | assignment | 값을 대상에 대입합니다: Points=state.Points.Where(p=>p.CellNo==3).ToArray() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==3).ToArray() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>p.CellNo==3) |
| 344 | local-declaration | 지역 변수를 선언합니다: var direct=state with{Points=state.Points.Where(p=>p.CellNo==3).ToArray()}; |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: direct=state with{Points=state.Points.Where(p=>p.CellNo==3).ToArray()} |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(direct,direct.Points,direct.Points,[],null,null,"level","single-after-overview",false) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(2,new Vector(12,-8)) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(12,-8) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",new Point(2,2),ModifierKeys.None,2) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(2,2) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_blank_double_click_down_fits_current_single_cell_without_work",map.Zoom==1&&map.Pan==default&&navigation.Count==0&&selection.Count==0&&work==0&&!Field<bool>(map,"_gesture")) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_gesture") |
| 349 | assignment | 값을 대상에 대입합니다: Points=[] |
| 349 | assignment | 값을 대상에 대입합니다: CellLayouts=[new(){CellNo=99,Enabled=false,BoundaryMm=[new(0,0),new(200,0),new(200,300),new(0,300)]}] |
| 349 | assignment | 값을 대상에 대입합니다: CellNo=99 |
| 349 | assignment | 값을 대상에 대입합니다: Enabled=false |
| 349 | assignment | 값을 대상에 대입합니다: BoundaryMm=[new(0,0),new(200,0),new(200,300),new(0,300)] |
| 349 | assignment | 값을 대상에 대입합니다: GlassWidthMm=0 |
| 349 | assignment | 값을 대상에 대입합니다: GlassHeightMm=0 |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){CellNo=99,Enabled=false,BoundaryMm=[new(0,0),new(200,0),new(200,300),new(0,300)]} |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(200,0) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(200,300) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,300) |
| 349 | local-declaration | 지역 변수를 선언합니다: var geometryOnly=state with{Points=[],CellLayouts=[new(){CellNo=99,Enabled=false,BoundaryMm=[new(0,0),new(200,0),new(200,300),new(0,300)]}],GlassWidthMm=0,GlassHeightMm=0}; |
| 349 | variable-initializer | 변수의 초기값을 지정합니다: geometryOnly=state with{Points=[],CellLayouts=[new(){CellNo=99,Enabled=false,BoundaryMm=[new(0,0),new(200,0),new(200,300),new(0,300)]}],GlassWidthMm=0,GlassHeightMm=0} |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(geometryOnly) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(Rect Bounds,Rect Grid,string Title,string Extents)>>(map,"_frames").Single() |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(Rect Bounds,Rect Grid,string Title,string Extents)>>(map,"_frames") |
| 350 | local-declaration | 지역 변수를 선언합니다: var frame=Field<List<(Rect Bounds,Rect Grid,string Title,string Extents)>>(map,"_frames").Single().Bounds; |
| 350 | variable-initializer | 변수의 초기값을 지정합니다: frame=Field<List<(Rect Bounds,Rect Grid,string Title,string Extents)>>(map,"_frames").Single().Bounds |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(Screen(new(frame.Left+frame.Width/2,frame.Top+frame.Height/2))) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(new(frame.Left+frame.Width/2,frame.Top+frame.Height/2)) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(frame.Left+frame.Width/2,frame.Top+frame.Height/2) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_geometry_only_cell_body_is_still_navigable",Field<bool>(map,"_hasRecipeLayout")&&navigation.SequenceEqual([99])&&selection.Count==0) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_hasRecipeLayout") |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([99]) |
| 353 | assignment | 값을 대상에 대입합니다: Key="NAV-ROTATED" |
| 353 | assignment | 값을 대상에 대입합니다: CellNo=90 |
| 353 | assignment | 값을 대상에 대입합니다: Row=0 |
| 353 | assignment | 값을 대상에 대입합니다: Column=0 |
| 353 | assignment | 값을 대상에 대입합니다: IsMasked=false |
| 353 | local-declaration | 지역 변수를 선언합니다: var rotatedPoint=target with{Key="NAV-ROTATED",CellNo=90,Row=0,Column=0,IsMasked=false}; |
| 353 | variable-initializer | 변수의 초기값을 지정합니다: rotatedPoint=target with{Key="NAV-ROTATED",CellNo=90,Row=0,Column=0,IsMasked=false} |
| 354 | assignment | 값을 대상에 대입합니다: Points=[rotatedPoint] |
| 354 | assignment | 값을 대상에 대입합니다: CellLayouts=[new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]}] |
| 354 | assignment | 값을 대상에 대입합니다: CellNo=90 |
| 354 | assignment | 값을 대상에 대입합니다: BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)] |
| 354 | assignment | 값을 대상에 대입합니다: GlassWidthMm=0 |
| 354 | assignment | 값을 대상에 대입합니다: GlassHeightMm=0 |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]} |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(300,120) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(240,420) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-60,300) |
| 354 | local-declaration | 지역 변수를 선언합니다: var rotated=state with{Points=[rotatedPoint],CellLayouts=[new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]}],GlassWidthMm=0,GlassHeightMm=0}; |
| 354 | variable-initializer | 변수의 초기값을 지정합니다: rotated=state with{Points=[rotatedPoint],CellLayouts=[new(){CellNo=90,BoundaryMm=[new(0,0),new(300,120),new(240,420),new(-60,300)]}],GlassWidthMm=0,GlassHeightMm=0} |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(rotated) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<Point[]>>(map,"_overviewFrames").Single() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<Point[]>>(map,"_overviewFrames") |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(polygon.Average(p=>p.X),polygon.Average(p=>p.Y)) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.Average(p=>p.X) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: polygon.Average(p=>p.Y) |
| 355 | local-declaration | 지역 변수를 선언합니다: var polygon=Field<List<Point[]>>(map,"_overviewFrames").Single(); |
| 355 | local-declaration | 지역 변수를 선언합니다: var centre=new Point(polygon.Average(p=>p.X),polygon.Average(p=>p.Y)); |
| 355 | variable-initializer | 변수의 초기값을 지정합니다: polygon=Field<List<Point[]>>(map,"_overviewFrames").Single() |
| 355 | variable-initializer | 변수의 초기값을 지정합니다: centre=new Point(polygon.Average(p=>p.X),polygon.Average(p=>p.Y)) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(Screen(centre)) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(centre) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_rotated_cell_interior_navigates",navigation.SequenceEqual([90])&&selection.Count==0) |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([90]) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.Clear() |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(new(rotatedBounds.Left+1,rotatedBounds.Bottom-1)) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(rotatedBounds.Left+1,rotatedBounds.Bottom-1) |
| 357 | local-declaration | 지역 변수를 선언합니다: var rotatedBounds=Slots(map)[rotatedPoint.Key]; |
| 357 | local-declaration | 지역 변수를 선언합니다: var outside=Screen(new(rotatedBounds.Left+1,rotatedBounds.Bottom-1)); |
| 357 | variable-initializer | 변수의 초기값을 지정합니다: rotatedBounds=Slots(map)[rotatedPoint.Key] |
| 357 | variable-initializer | 변수의 초기값을 지정합니다: outside=Screen(new(rotatedBounds.Left+1,rotatedBounds.Bottom-1)) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(outside) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_rotated_cell_bbox_outside_shape_does_not_navigate",Invoke(map,"HitOverviewCell",outside) is null&&navigation.Count==0&&selection.Count==0) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"HitOverviewCell",outside) |
| 359 | assignment | 값을 대상에 대입합니다: CellLayouts=[] |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state with{CellLayouts=[]}) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Click(Screen(new(fallback.Left+fallback.Width/2,fallback.Top+fallback.Height/2))) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(new(fallback.Left+fallback.Width/2,fallback.Top+fallback.Height/2)) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(fallback.Left+fallback.Width/2,fallback.Top+fallback.Height/2) |
| 359 | local-declaration | 지역 변수를 선언합니다: var fallback=Slots(map)[target.Key]; |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: fallback=Slots(map)[target.Key] |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_missing_recipe_geometry_keeps_logical_cell_navigation",!Field<bool>(map,"_hasRecipeLayout")&&navigation.SequenceEqual([3])&&selection.Count==0) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_hasRecipeLayout") |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([3]) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="overview-pointer-policy",navigation="release-only, includes measurement and filtered slots",selection="rectangle drag only; Ctrl additive",thresholdDip=4,deviceRequests=work}) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunOverviewPointerGestureChecks"]
 N0["L336 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Configure` · L276–281

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:276–281](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L276-L281)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>?, bool) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| visible | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? | None | True / null |
| overview | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 278 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:336 |
| 279 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 279 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | navigation.Clear | resolved | void System.Collections.Generic.List<int>.Clear() |
| 280 | selection.Clear | resolved | void System.Collections.Generic.List<Drilling.UI.Views.CManualInspectionSelectionEventArgs>.Clear() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 278 | assignment | 값을 대상에 대입합니다: map.IsPanTool=false |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(snapshot,snapshot.Points,visible??snapshot.Points,[],null,null,"level","pointer-regression",overview) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.Clear() |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selection.Clear() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Screen` · L282–282

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:282–282](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L282-L282)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Screen(Point) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | Point | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 282 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(p.X*map.Zoom+map.Pan.X,p.Y*map.Zoom+map.Pan.Y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Centre` · L283–284

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:283–284](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L283-L284)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Centre(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 284 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 284 | Screen | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 284 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(new Point(r.Left+r.Width/2,r.Top+r.Height/2)) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left+r.Width/2,r.Top+r.Height/2) |
| 284 | local-declaration | 지역 변수를 선언합니다: var r=Slots(map)[key]; |
| 284 | return | 호출자에게 값 또는 제어를 반환합니다: return Screen(new Point(r.Left+r.Width/2,r.Top+r.Height/2)); |
| 284 | variable-initializer | 변수의 초기값을 지정합니다: r=Slots(map)[key] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Header` · L285–286

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:285–286](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L285-L286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Header(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 286 | Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First | resolved | (int CellNo, Rect Header, Rect AllCells) System.Collections.Generic.IEnumerable<(int CellNo, Rect Header, Rect AllCells)>.First<(int CellNo, Rect Header, Rect AllCells)>(System.Func<(int CellNo, Rect Header, Rect AllCells), bool>) |
| 286 | Field<List<(int CellNo,Rect Header,Rect AllCells)>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 286 | Screen | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 286 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First(h=>h.CellNo==cell) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders") |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Screen(new(r.Left+r.Width/2,r.Top+r.Height/2)) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(r.Left+r.Width/2,r.Top+r.Height/2) |
| 286 | local-declaration | 지역 변수를 선언합니다: var r=Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First(h=>h.CellNo==cell).Header; |
| 286 | return | 호출자에게 값 또는 제어를 반환합니다: return Screen(new(r.Left+r.Width/2,r.Top+r.Height/2)); |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: r=Field<List<(int CellNo,Rect Header,Rect AllCells)>>(map,"_cellHeaders").First(h=>h.CellNo==cell).Header |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Down` · L287–287

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:287–287](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L287-L287)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Down(Point, ModifierKeys) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |
| modifiers | ModifierKeys | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 287 | Invoke | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",at,modifiers,1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Up` · L288–288

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:288–288](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L288-L288)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Up(Point) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 288 | Invoke | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"CompletePointerGesture",at) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Click` · L289–289

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:289–289](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L289-L289)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Click(Point, ModifierKeys) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| at | Point | None | False /  |
| modifiers | ModifierKeys | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 289 | Down | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 289 | Up | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 289 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Down(at,modifiers) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Up(at) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunEmptyReviewMenuChecks` · L364–400

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:364–400](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L364-L400)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunEmptyReviewMenuChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 366 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 368 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:192 |
| 369 | new Window | unresolved | None |
| 369 | window.Show | unresolved | None |
| 369 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 372 | new CManualInspectionUiSnapshot | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 373 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 373 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 373 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 373 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 374 | menu.Items.OfType<MenuItem>().Single | unresolved | None |
| 374 | menu.Items.OfType<MenuItem> | unresolved | None |
| 374 | .ToString | unresolved | None |
| 375 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 379 | new CManualInspectionUiSnapshot | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 380 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 380 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 381 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 381 | new Point | unresolved | None |
| 382 | Invoke | candidate | OverloadResolutionFailure |
| 382 | Invoke | candidate | OverloadResolutionFailure |
| 382 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 383 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 384 | window.Close | unresolved | None |
| 387 | new CManualInspectionUiSnapshot | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 388 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 389 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 390 | new Window | unresolved | None |
| 390 | host.Show | unresolved | None |
| 390 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 391 | view.FindName | unresolved | None |
| 392 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 392 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 392 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 393 | initialMap.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 393 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 394 | menu.Items.OfType<MenuItem>().Single | unresolved | None |
| 394 | menu.Items.OfType<MenuItem> | unresolved | None |
| 394 | .ToString | unresolved | None |
| 395 | Test | candidate | OverloadResolutionFailure |
| 396 | moveMeasure.RaiseEvent | unresolved | None |
| 396 | new RoutedEventArgs | unresolved | None |
| 396 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 397 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 398 | host.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 366 | assignment | 값을 대상에 대입합니다: IsMasked=false |
| 366 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 366 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 366 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 366 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 366 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(1) |
| 366 | local-declaration | 지역 변수를 선언합니다: var seed=Snapshot(1).Points[0] with{IsMasked=false,IsProxy=false,ReferenceKey="",WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null, OriginalJudge="UNMEASURED",OriginalXUm=null,OriginalYUm=null,Source="KEPT",HasAppliedOffse |
| 366 | variable-initializer | 변수의 초기값을 지정합니다: seed=Snapshot(1).Points[0] with{IsMasked=false,IsProxy=false,ReferenceKey="",WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null, OriginalJudge="UNMEASURED",OriginalXUm=null,OriginalYUm=null,Source="KEPT",HasAppliedOffset=fa |
| 367 | assignment | 값을 대상에 대입합니다: OriginalJudge="UNMEASURED" |
| 367 | assignment | 값을 대상에 대입합니다: OriginalXUm=null |
| 367 | assignment | 값을 대상에 대입합니다: OriginalYUm=null |
| 367 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 367 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 367 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 368 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested+=(_,_)=>work++ |
| 368 | local-declaration | 지역 변수를 선언합니다: var map=new CManualInspectionMapControl(); |
| 368 | local-declaration | 지역 변수를 선언합니다: var work=0; |
| 368 | variable-initializer | 변수의 초기값을 지정합니다: map=new CManualInspectionMapControl() |
| 368 | variable-initializer | 변수의 초기값을 지정합니다: work=0 |
| 369 | assignment | 값을 대상에 대입합니다: Width=700 |
| 369 | assignment | 값을 대상에 대입합니다: Height=500 |
| 369 | assignment | 값을 대상에 대입합니다: Content=map |
| 369 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 369 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 369 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 369 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 369 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=700,Height=500,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 369 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=700,Height=500,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=700,Height=500,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 370 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in new[]{(Name:"fresh_empty",Applied:false,Pending:false),(Name:"saved_init",Applied:true,Pending:false),(Name:"unsaved_init_draft",Applied:true,Pending:true)}) |
| 372 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=entry.Applied |
| 372 | assignment | 값을 대상에 대입합니다: Version=701 |
| 372 | assignment | 값을 대상에 대입합니다: RecipeId="EMPTY-STATE" |
| 372 | assignment | 값을 대상에 대입합니다: RunId="NO-DEVICE" |
| 372 | assignment | 값을 대상에 대입합니다: Points=[point] |
| 372 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=entry.Pending |
| 372 | assignment | 값을 대상에 대입합니다: OffsetInitPending=entry.Pending |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiSnapshot{Version=701,RecipeId="EMPTY-STATE",RunId="NO-DEVICE",Points=[point],IsOffsetEditPending=entry.Pending,OffsetInitPending=entry.Pending} |
| 372 | local-declaration | 지역 변수를 선언합니다: var point=seed with{HasAppliedOffset=entry.Applied}; |
| 372 | local-declaration | 지역 변수를 선언합니다: var state=new CManualInspectionUiSnapshot{Version=701,RecipeId="EMPTY-STATE",RunId="NO-DEVICE",Points=[point],IsOffsetEditPending=entry.Pending,OffsetInitPending=entry.Pending}; |
| 372 | variable-initializer | 변수의 초기값을 지정합니다: point=seed with{HasAppliedOffset=entry.Applied} |
| 372 | variable-initializer | 변수의 초기값을 지정합니다: state=new CManualInspectionUiSnapshot{Version=701,RecipeId="EMPTY-STATE",RunId="NO-DEVICE",Points=[point],IsOffsetEditPending=entry.Pending,OffsetInitPending=entry.Pending} |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(state,state.Points,state.Points,[point.Key],point.Key,null,"level","empty-menu") |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()=="이동 후 측정") |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 374 | local-declaration | 지역 변수를 선언합니다: var menu=map.ContextMenu!; |
| 374 | local-declaration | 지역 변수를 선언합니다: var action=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()=="이동 후 측정"); |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: menu=map.ContextMenu! |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: action=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()=="이동 후 측정") |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("move_measure_menu_"+entry.Name+"_depends_on_pending_edit_not_empty_value",action.IsEnabled==!entry.Pending&&work==0) |
| 376 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 378 | assignment | 값을 대상에 대입합니다: maskedFocus=args |
| 378 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.SelectionRequested+=(_,args)=>maskedFocus=args |
| 378 | local-declaration | 지역 변수를 선언합니다: CManualInspectionSelectionEventArgs? maskedFocus=null; |
| 378 | variable-initializer | 변수의 초기값을 지정합니다: maskedFocus=null |
| 379 | assignment | 값을 대상에 대입합니다: IsMasked=true |
| 379 | assignment | 값을 대상에 대입합니다: Version=708 |
| 379 | assignment | 값을 대상에 대입합니다: RecipeId="MASKED-REFERENCE" |
| 379 | assignment | 값을 대상에 대입합니다: RunId="NO-DEVICE" |
| 379 | assignment | 값을 대상에 대입합니다: Points=[maskedPoint] |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiSnapshot{Version=708,RecipeId="MASKED-REFERENCE",RunId="NO-DEVICE",Points=[maskedPoint]} |
| 379 | local-declaration | 지역 변수를 선언합니다: var maskedPoint=seed with{IsMasked=true}; |
| 379 | local-declaration | 지역 변수를 선언합니다: var maskedState=new CManualInspectionUiSnapshot{Version=708,RecipeId="MASKED-REFERENCE",RunId="NO-DEVICE",Points=[maskedPoint]}; |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: maskedPoint=seed with{IsMasked=true} |
| 379 | variable-initializer | 변수의 초기값을 지정합니다: maskedState=new CManualInspectionUiSnapshot{Version=708,RecipeId="MASKED-REFERENCE",RunId="NO-DEVICE",Points=[maskedPoint]} |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(maskedState,maskedState.Points,maskedState.Points,[],null,null,"level","masked-reference") |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(maskedRect.Left+maskedRect.Width/2,maskedRect.Top+maskedRect.Height/2) |
| 381 | local-declaration | 지역 변수를 선언합니다: var maskedRect=Slots(map)[maskedPoint.Key]; |
| 381 | local-declaration | 지역 변수를 선언합니다: var maskedAt=new Point(maskedRect.Left+maskedRect.Width/2,maskedRect.Top+maskedRect.Height/2); |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: maskedRect=Slots(map)[maskedPoint.Key] |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: maskedAt=new Point(maskedRect.Left+maskedRect.Width/2,maskedRect.Top+maskedRect.Height/2) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",maskedAt,ModifierKeys.None,1) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"CompletePointerGesture",maskedAt) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("masked_point_click_can_focus_reference_without_selecting_measurement_target",maskedFocus is{Additive:true,FocusKey:var maskedKey}&&maskedKey==maskedPoint.Key&&maskedFocus.Keys.Count==0&&work==0&&map.ContextMenu?.Is… |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 385 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in new[]{(Name:"initial_empty_model",Applied:false),(Name:"loaded_saved_init_model",Applied:true)}) |
| 387 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=entry.Applied |
| 387 | assignment | 값을 대상에 대입합니다: Version=711 |
| 387 | assignment | 값을 대상에 대입합니다: RecipeId="INITIAL-MODEL" |
| 387 | assignment | 값을 대상에 대입합니다: RunId="NO-DEVICE" |
| 387 | assignment | 값을 대상에 대입합니다: Points=[point] |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiSnapshot{Version=711,RecipeId="INITIAL-MODEL",RunId="NO-DEVICE",Points=[point]} |
| 387 | local-declaration | 지역 변수를 선언합니다: var point=seed with{HasAppliedOffset=entry.Applied}; |
| 387 | local-declaration | 지역 변수를 선언합니다: var state=new CManualInspectionUiSnapshot{Version=711,RecipeId="INITIAL-MODEL",RunId="NO-DEVICE",Points=[point]}; |
| 387 | variable-initializer | 변수의 초기값을 지정합니다: point=seed with{HasAppliedOffset=entry.Applied} |
| 387 | variable-initializer | 변수의 초기값을 지정합니다: state=new CManualInspectionUiSnapshot{Version=711,RecipeId="INITIAL-MODEL",RunId="NO-DEVICE",Points=[point]} |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 388 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 388 | local-declaration | 지역 변수를 선언합니다: var confirms=0; |
| 388 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 388 | variable-initializer | 변수의 초기값을 지정합니다: confirms=0 |
| 389 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 389 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>{confirms++;return false;} |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirms++;return false;}} |
| 389 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirms++;return false;}}; |
| 389 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 389 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirms++;return false;}} |
| 390 | assignment | 값을 대상에 대입합니다: Width=1120 |
| 390 | assignment | 값을 대상에 대입합니다: Height=560 |
| 390 | assignment | 값을 대상에 대입합니다: Content=view |
| 390 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 390 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 390 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 390 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 390 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Show() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 390 | local-declaration | 지역 변수를 선언합니다: var host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 391 | local-declaration | 지역 변수를 선언합니다: var initialMap=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: initialMap=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([point.Key],point.Key)) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([point.Key],point.Key) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialMap.ShowOperationMenu() |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 393 | local-declaration | 지역 변수를 선언합니다: var menu=initialMap.ContextMenu!; |
| 393 | variable-initializer | 변수의 초기값을 지정합니다: menu=initialMap.ContextMenu! |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()=="이동 후 측정") |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 394 | local-declaration | 지역 변수를 선언합니다: var moveMeasure=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()=="이동 후 측정"); |
| 394 | variable-initializer | 변수의 초기값을 지정합니다: moveMeasure=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()=="이동 후 측정") |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("view_"+entry.Name+"_offers_move_measure_before_any_edit",moveMeasure.IsEnabled&&!fake.Snapshot.IsOffsetEditPending&&fake.Calls.Count==0) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: moveMeasure.RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("view_"+entry.Name+"_reaches_movement_confirmation_instead_of_empty_value_gate",confirms==1&&fake.Calls.Count==0) |
| 398 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunEmptyReviewMenuChecks"]
 N0["L370 foreach"]
 M -->|포함| N0
 N1["L385 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunMapKeyboardChecks` · L402–513

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:402–513](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L402-L513)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunMapKeyboardChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 404 | OverviewSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 405 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 406 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:192 |
| 407 | new Window | unresolved | None |
| 408 | window.Show | unresolved | None |
| 408 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 412 | selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 412 | selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 413 | Publish | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 421 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 422 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 422 | KeyPress | candidate | OverloadResolutionFailure |
| 422 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 422 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 423 | KeyPress | candidate | OverloadResolutionFailure |
| 424 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 424 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 425 | KeyPress | candidate | OverloadResolutionFailure |
| 426 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 426 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 426 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 426 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 427 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 427 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 428 | KeyPress | candidate | OverloadResolutionFailure |
| 428 | KeyPress | candidate | OverloadResolutionFailure |
| 429 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 429 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 430 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 430 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 430 | KeyPress | candidate | OverloadResolutionFailure |
| 431 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 431 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 431 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 431 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 431 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 432 | KeyPress | candidate | OverloadResolutionFailure |
| 433 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 433 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 433 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 433 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 433 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 433 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 434 | KeyPress | candidate | OverloadResolutionFailure |
| 434 | KeyPress | candidate | OverloadResolutionFailure |
| 435 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 435 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 435 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 435 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 436 | KeyPress | candidate | OverloadResolutionFailure |
| 436 | KeyPress | candidate | OverloadResolutionFailure |
| 436 | KeyPress | candidate | OverloadResolutionFailure |
| 437 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 437 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 437 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 437 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 437 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 438 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 438 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 438 | KeyPress | candidate | OverloadResolutionFailure |
| 439 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 439 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 439 | selected.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 439 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 440 | KeyPress | candidate | OverloadResolutionFailure |
| 441 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 441 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 441 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 441 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 441 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 442 | KeyPress | candidate | OverloadResolutionFailure |
| 443 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 443 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 443 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 443 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 444 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 444 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 444 | KeyPress | candidate | OverloadResolutionFailure |
| 445 | selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 445 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 445 | selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 445 | Publish | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 445 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 445 | KeyPress | candidate | OverloadResolutionFailure |
| 446 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 446 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 446 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 446 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 446 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 447 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 447 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 447 | KeyPress | candidate | OverloadResolutionFailure |
| 448 | state.Points.Select(p=>p with{WorkingJudge="OK"}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 448 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 448 | Publish | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 448 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 448 | KeyPress | candidate | OverloadResolutionFailure |
| 449 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 449 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 449 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 449 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 449 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 449 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 450 | initial.Points.Select(p=>p.CellNo==3&&p.Row==0&&p.Column==1?p with{IsMasked=true}:p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 450 | initial.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 451 | mask.Where(p=>!(p.CellNo==3&&p.Row==0&&p.Column==2)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 451 | mask.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 452 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 452 | mask.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 452 | KeyPress | candidate | OverloadResolutionFailure |
| 453 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 453 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 454 | KeyPress | candidate | OverloadResolutionFailure |
| 455 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 455 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 456 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 456 | mask.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 456 | KeyPress | candidate | OverloadResolutionFailure |
| 457 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 457 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 457 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 457 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 457 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 458 | initial.Points.Where(p=>p.CellNo==3&&!(p.Row==0&&p.Column>=2)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 458 | initial.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 459 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 459 | initial.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 459 | KeyPress | candidate | OverloadResolutionFailure |
| 460 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 460 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 461 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 461 | initial.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 461 | KeyPress | candidate | OverloadResolutionFailure |
| 462 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 462 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 463 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 463 | initial.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 463 | KeyPress | candidate | OverloadResolutionFailure |
| 464 | state.Points.Where(p=>!(p.CellNo==3&&p.Column==0)).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 464 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 464 | Publish | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | KeyPress | candidate | OverloadResolutionFailure |
| 465 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 465 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 465 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 465 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 466 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 466 | initial.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 466 | KeyPress | candidate | OverloadResolutionFailure |
| 467 | Publish | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 467 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 467 | KeyPress | candidate | OverloadResolutionFailure |
| 468 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 468 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 468 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 468 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 469 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 469 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 469 | KeyPress | candidate | OverloadResolutionFailure |
| 470 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 470 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 471 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 471 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 471 | KeyPress | candidate | OverloadResolutionFailure |
| 472 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 472 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 473 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 473 | initial.Points.Where(p=>p.CellNo==10).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 473 | initial.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 473 | initial.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 473 | KeyPress | candidate | OverloadResolutionFailure |
| 474 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 474 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 475 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 475 | KeyPress | candidate | OverloadResolutionFailure |
| 476 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 477 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 477 | initial.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 478 | KeyPress | candidate | OverloadResolutionFailure |
| 479 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 479 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 480 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 480 | new Vector | unresolved | None |
| 480 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 480 | KeyPress | candidate | OverloadResolutionFailure |
| 481 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 481 | new Rect | unresolved | None |
| 481 | new Point | unresolved | None |
| 481 | new Size | unresolved | None |
| 482 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 483 | selected.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 484 | KeyPress | candidate | OverloadResolutionFailure |
| 485 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 485 | new Vector | unresolved | None |
| 485 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 486 | KeyPress | candidate | OverloadResolutionFailure |
| 487 | Test | candidate | OverloadResolutionFailure |
| 487 | menu.Items.OfType<MenuItem>().Any | unresolved | None |
| 487 | menu.Items.OfType<MenuItem> | unresolved | None |
| 487 | .ToString | unresolved | None |
| 488 | KeyPress | candidate | OverloadResolutionFailure |
| 488 | KeyPress | candidate | OverloadResolutionFailure |
| 489 | Test | candidate | OverloadResolutionFailure |
| 489 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 489 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 490 | Test | candidate | OverloadResolutionFailure |
| 490 | KeyPress | candidate | OverloadResolutionFailure |
| 490 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 491 | KeyPress | candidate | OverloadResolutionFailure |
| 492 | Test | candidate | OverloadResolutionFailure |
| 493 | KeyPress | candidate | OverloadResolutionFailure |
| 493 | selected.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 494 | Test | candidate | OverloadResolutionFailure |
| 494 | map.TryCancelGesture | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.TryCancelGesture() · Drilling.UI/Views/CManualInspectionMapControl.cs:359 |
| 494 | selected.SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 495 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 495 | initial.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 496 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 496 | new Point | unresolved | None |
| 497 | Invoke | candidate | OverloadResolutionFailure |
| 497 | KeyPress | candidate | OverloadResolutionFailure |
| 497 | Invoke | candidate | OverloadResolutionFailure |
| 497 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 498 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 498 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 499 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 499 | KeyPress | candidate | OverloadResolutionFailure |
| 500 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 500 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 501 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 501 | Slots(map).Where(p=>!state.Points.Single(s=>s.Key==p.Key).IsMasked).All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>>.All<System.Collections.Generic.KeyValuePair<string, Rect>>(System.Func<System.Collections.Generic.KeyValuePair<string, Rect>, bool>) |
| 501 | Slots(map).Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>>.Where<System.Collections.Generic.KeyValuePair<string, Rect>>(System.Func<System.Collections.Generic.KeyValuePair<string, Rect>, bool>) |
| 501 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 501 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 502 | KeyPress | candidate | OverloadResolutionFailure |
| 502 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 502 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 503 | window.Close | unresolved | None |
| 506 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 506 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 507 | new Window | unresolved | None |
| 507 | host.Show | unresolved | None |
| 507 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 508 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 508 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 508 | view.FindName | unresolved | None |
| 509 | new KeyEventArgs | unresolved | None |
| 509 | PresentationSource.FromVisual | unresolved | None |
| 510 | native.RaiseEvent | unresolved | None |
| 510 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 511 | Test | candidate | OverloadResolutionFailure |
| 511 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 511 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 512 | host.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverviewSnapshot() |
| 404 | local-declaration | 지역 변수를 선언합니다: var initial=OverviewSnapshot(); |
| 404 | local-declaration | 지역 변수를 선언합니다: var state=initial; |
| 404 | local-declaration | 지역 변수를 선언합니다: var visible=state.Points; |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: initial=OverviewSnapshot() |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: state=initial |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: visible=state.Points |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 405 | local-declaration | 지역 변수를 선언합니다: var selected=new HashSet<string>(); |
| 405 | local-declaration | 지역 변수를 선언합니다: string? focus=null; |
| 405 | local-declaration | 지역 변수를 선언합니다: var selections=0; |
| 405 | local-declaration | 지역 변수를 선언합니다: var navigation=0; |
| 405 | local-declaration | 지역 변수를 선언합니다: var work=0; |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: selected=new HashSet<string>() |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: focus=null |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: selections=0 |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: navigation=0 |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: work=0 |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 406 | local-declaration | 지역 변수를 선언합니다: var map=new CManualInspectionMapControl(); |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: map=new CManualInspectionMapControl() |
| 407 | assignment | 값을 대상에 대입합니다: Width=900 |
| 407 | assignment | 값을 대상에 대입합니다: Height=700 |
| 407 | assignment | 값을 대상에 대입합니다: Content=map |
| 407 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 407 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 407 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 407 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 407 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=900,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 407 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=900,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=900,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 410 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.SelectionRequested+=(_,args)=> { selections++;if(!args.Additive)selected.Clear();foreach(var key in args.Keys)selected.Add(key); if(args.FocusKey is not null)focus=args.FocusKey;Publish(); } |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Clear() |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Add(key) |
| 412 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in args.Keys) |
| 412 | if | 조건에 따라 분기합니다: if (!args.Additive) |
| 413 | assignment | 값을 대상에 대입합니다: focus=args.FocusKey |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 413 | if | 조건에 따라 분기합니다: if (args.FocusKey is not null) |
| 415 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.CellRequested+=(_,_)=>navigation++ |
| 415 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested+=(_,_)=>work++ |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure() |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_without_focus_selects_first_visible_point_without_cell_navigation",KeyPress(Key.Right)&&focus==Point(3,0,0)&&selected.SetEquals([focus!])&&selections==1&&navigation==0&&work==0) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,0) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([focus!]) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_right_follows_displayed_row_across_head_numbers",focus==Point(3,0,1)&&selected.Count==1&&navigation==0&&work==0) |
| 424 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,1) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Control) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_ctrl_arrow_selects_column_end_as_one_point",focus==Point(8,3,1)&&selected.SetEquals([Point(8,3,1)])) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(8,3,1) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(8,3,1)]) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(8,3,1) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:Point(3,1,1)) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Left) |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Up) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_left_and_up_return_to_visual_neighbours",focus==Point(3,0,0)&&selected.Count==1) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,0) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:Point(3,1,1)) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 430 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Shift) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_shift_arrow_extends_from_fixed_anchor",focus==Point(3,1,2)&&selected.SetEquals([Point(3,1,1),Point(3,1,2)])) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,2) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,1,1),Point(3,1,2)]) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,2) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Shift) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_shift_two_axes_forms_rectangular_range",selected.SetEquals([Point(3,1,1),Point(3,1,2),Point(3,2,1),Point(3,2,2)])) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,1,1),Point(3,1,2),Point(3,2,1),Point(3,2,2)]) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,2) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,2,1) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,2,2) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Left,ModifierKeys.Shift) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Up,ModifierKeys.Shift) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_reverse_shift_shrinks_back_to_anchor",focus==Point(3,1,1)&&selected.SetEquals([Point(3,1,1)])) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,1,1)]) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Left,ModifierKeys.Shift) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Shift) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_plain_arrow_resets_range_anchor",focus==Point(3,2,1)&&selected.SetEquals([Point(3,1,1),Point(3,2,1)])) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,2,1) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,1,1),Point(3,2,1)]) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,2,1) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:Point(3,1,1)) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Control&#124;ModifierKeys.Shift) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_ctrl_shift_selects_rectangular_range_to_visual_row_end",focus==Point(10,1,3)&&selected.Count==7&&selected.All(key=>state.Points.Single(p=>p.Key==key).Row==1)) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,1,3) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.All(key=>state.Points.Single(p=>p.Key==key).Row==1) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(p=>p.Key==key) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Left,ModifierKeys.Control&#124;ModifierKeys.Shift) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_reverse_ctrl_shift_contracts_range_instead_of_union",focus==Point(3,1,0)&&selected.SetEquals([Point(3,1,0),Point(3,1,1)])) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,0) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,1,0),Point(3,1,1)]) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,0) |
| 441 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Control) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_ctrl_without_shift_collapses_previous_range",focus==Point(10,1,3)&&selected.SetEquals([Point(10,1,3)])) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,1,3) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(10,1,3)]) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,1,3) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:Point(3,1,1)) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Shift) |
| 445 | assignment | 값을 대상에 대입합니다: focus=Point(10,2,1) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Clear() |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,2,1) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Add(focus) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Shift) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_external_selection_resets_old_anchor",focus==Point(10,3,1)&&selected.SetEquals([Point(10,2,1),Point(10,3,1)])) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,3,1) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(10,2,1),Point(10,3,1)]) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,2,1) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,3,1) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:Point(3,1,1)) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Shift) |
| 448 | assignment | 값을 대상에 대입합니다: state=state with{Version=state.Version+1,Points=state.Points.Select(p=>p with{WorkingJudge="OK"}).ToArray()} |
| 448 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 448 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select(p=>p with{WorkingJudge="OK"}).ToArray() |
| 448 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 448 | assignment | 값을 대상에 대입합니다: visible=state.Points |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(p=>p with{WorkingJudge="OK"}).ToArray() |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(p=>p with{WorkingJudge="OK"}) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Shift) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_measurement_status_refresh_keeps_same_geometry_anchor",selected.SetEquals([Point(3,1,1),Point(3,1,2),Point(3,2,1),Point(3,2,2)])) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,1,1),Point(3,1,2),Point(3,2,1),Point(3,2,2)]) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,2) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,2,1) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,2,2) |
| 450 | assignment | 값을 대상에 대입합니다: IsMasked=true |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Select(p=>p.CellNo==3&&p.Row==0&&p.Column==1?p with{IsMasked=true}:p).ToArray() |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Select(p=>p.CellNo==3&&p.Row==0&&p.Column==1?p with{IsMasked=true}:p) |
| 450 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.CellNo==3&&p.Row==0&&p.Column==1?p with{IsMasked=true}:p |
| 450 | local-declaration | 지역 변수를 선언합니다: var mask=initial.Points.Select(p=>p.CellNo==3&&p.Row==0&&p.Column==1?p with{IsMasked=true}:p).ToArray(); |
| 450 | variable-initializer | 변수의 초기값을 지정합니다: mask=initial.Points.Select(p=>p.CellNo==3&&p.Row==0&&p.Column==1?p with{IsMasked=true}:p).ToArray() |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mask.Where(p=>!(p.CellNo==3&&p.Row==0&&p.Column==2)).ToArray() |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mask.Where(p=>!(p.CellNo==3&&p.Row==0&&p.Column==2)) |
| 451 | local-declaration | 지역 변수를 선언합니다: var filtered=mask.Where(p=>!(p.CellNo==3&&p.Row==0&&p.Column==2)).ToArray(); |
| 451 | variable-initializer | 변수의 초기값을 지정합니다: filtered=mask.Where(p=>!(p.CellNo==3&&p.Row==0&&p.Column==2)).ToArray() |
| 452 | assignment | 값을 대상에 대입합니다: Points=mask |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(initial with{Points=mask},filtered,mask.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0).Key) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mask.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_skips_masked_and_filtered_positions",focus==Point(3,0,3)&&selected.Count==1,"Actual focus: "+focus) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,3) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_right_crosses_actual_cell_boundary_without_entering_single_cell",focus==Point(10,0,0)&&navigation==0&&work==0,"Actual focus: "+focus) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,0,0) |
| 456 | assignment | 값을 대상에 대입합니다: Points=mask |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(initial with{Points=mask},filtered,mask.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0).Key) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mask.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Shift) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_shift_range_excludes_masked_and_hidden_interior_points",focus==Point(3,0,3)&&selected.SetEquals([Point(3,0,0),Point(3,0,3)])) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,3) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,0,0),Point(3,0,3)]) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,0) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,3) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Where(p=>p.CellNo==3&&!(p.Row==0&&p.Column>=2)).ToArray() |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Where(p=>p.CellNo==3&&!(p.Row==0&&p.Column>=2)) |
| 458 | local-declaration | 지역 변수를 선언합니다: var rowOnly=initial.Points.Where(p=>p.CellNo==3&&!(p.Row==0&&p.Column>=2)).ToArray(); |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: rowOnly=initial.Points.Where(p=>p.CellNo==3&&!(p.Row==0&&p.Column>=2)).ToArray() |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(show:rowOnly,at:initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0).Key) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Control) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_ctrl_end_stays_on_filtered_logical_row_without_diagonal_wrap",focus==Point(3,0,1)&&selected.Count==1) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,1) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:initial.Points.First(p=>p.CellNo==10&&p.Row==3&&p.Column==3).Key) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>p.CellNo==10&&p.Row==3&&p.Column==3) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Control) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_ctrl_at_line_edge_never_wraps_into_another_row",focus==Point(10,3,3)&&selected.Count==1) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,3,3) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0).Key) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Shift) |
| 464 | assignment | 값을 대상에 대입합니다: visible=state.Points.Where(p=>!(p.CellNo==3&&p.Column==0)).ToArray() |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>!(p.CellNo==3&&p.Column==0)).ToArray() |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(p=>!(p.CellNo==3&&p.Column==0)) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Shift) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_filter_change_resets_old_anchor_to_current_visible_focus",selected.SetEquals([Point(3,0,1),Point(3,1,1)])) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,0,1),Point(3,1,1)]) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,1) |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0).Key) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right,ModifierKeys.Shift) |
| 467 | assignment | 값을 대상에 대입합니다: state=state with{RunId="NEW-COORDINATE-RUN"} |
| 467 | assignment | 값을 대상에 대입합니다: RunId="NEW-COORDINATE-RUN" |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 467 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Shift) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_source_frame_change_cannot_reuse_previous_anchor",selected.SetEquals([Point(3,0,1),Point(3,1,1)])) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals([Point(3,0,1),Point(3,1,1)]) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,1) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,1,1) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:Point(3,3,0)) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,3,0) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_down_crosses_to_cell_below_using_recipe_placement",focus==Point(8,0,0)&&navigation==0&&work==0) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(8,0,0) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:Point(8,0,3)) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(8,0,3) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_never_selects_disabled_cell_positions",state.Points.Single(p=>p.Key==focus).CellNo!=22&&navigation==0&&work==0) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(p=>p.Key==focus) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(show:initial.Points.Where(p=>p.CellNo==10).ToArray(),at:initial.Points.First(p=>p.CellNo==3).Key) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Where(p=>p.CellNo==10).ToArray() |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Where(p=>p.CellNo==10) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>p.CellNo==3) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Left) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_hidden_focus_restarts_at_visible_point",focus==Point(10,0,0)&&selected.Count==1) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(10,0,0) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(show:[]) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_empty_filtered_map_does_not_select_or_dispatch",selections==0&&work==0&&navigation==0) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0).Key) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Left) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_left_edge_does_not_wrap_or_replace_selection",focus==Point(3,0,0)&&selections==0) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,0) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(3,new Vector(-500,-500)) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-500,-500) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(rect.Left*map.Zoom+map.Pan.X,rect.Top*map.Zoom+map.Pan.Y),new Size(rect.Width*map.Zoom,rect.Height*map.Zoom)) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(rect.Left*map.Zoom+map.Pan.X,rect.Top*map.Zoom+map.Pan.Y) |
| 481 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(rect.Width*map.Zoom,rect.Height*map.Zoom) |
| 481 | local-declaration | 지역 변수를 선언합니다: var rect=Slots(map)[focus!]; |
| 481 | local-declaration | 지역 변수를 선언합니다: var screen=new Rect(new Point(rect.Left*map.Zoom+map.Pan.X,rect.Top*map.Zoom+map.Pan.Y),new Size(rect.Width*map.Zoom,rect.Height*map.Zoom)); |
| 481 | variable-initializer | 변수의 초기값을 지정합니다: rect=Slots(map)[focus!] |
| 481 | variable-initializer | 변수의 초기값을 지정합니다: screen=new Rect(new Point(rect.Left*map.Zoom+map.Pan.X,rect.Top*map.Zoom+map.Pan.Y),new Size(rect.Width*map.Zoom,rect.Height*map.Zoom)) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_selected_point_is_revealed_after_zoom_and_pan",screen.Left>=-.01&&screen.Top>=-.01&&screen.Right<=map.ActualWidth+.01&&screen.Bottom<=map.ActualHeight+.01) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.ToHashSet() |
| 483 | local-declaration | 지역 변수를 선언합니다: var beforeSelection=selected.ToHashSet(); |
| 483 | local-declaration | 지역 변수를 선언합니다: var beforeFocus=focus; |
| 483 | local-declaration | 지역 변수를 선언합니다: var pan=map.Pan; |
| 483 | variable-initializer | 변수의 초기값을 지정합니다: beforeSelection=selected.ToHashSet() |
| 483 | variable-initializer | 변수의 초기값을 지정합니다: beforeFocus=focus |
| 483 | variable-initializer | 변수의 초기값을 지정합니다: pan=map.Pan |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down,ModifierKeys.Alt&#124;ModifierKeys.Shift) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_alt_shift_arrow_still_pans_without_selection",map.Pan==pan+new Vector(0,100)&&selected.SetEquals(beforeSelection)&&focus==beforeFocus) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0,100) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals(beforeSelection) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Space) |
| 486 | local-declaration | 지역 변수를 선언합니다: var menu=map.ContextMenu!; |
| 486 | variable-initializer | 변수의 초기값을 지정합니다: menu=map.ContextMenu! |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_space_opens_existing_action_context_menu_without_executing",menu.IsOpen&&work==0&&menu.Items.OfType<MenuItem>().Any(item=>item.Header?.ToString()=="이동 후 측정")) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Any(item=>item.Header?.ToString()=="이동 후 측정") |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Space) |
| 488 | local-declaration | 지역 변수를 선언합니다: var handledArrow=KeyPress(Key.Down); |
| 488 | variable-initializer | 변수의 초기값을 지정합니다: handledArrow=KeyPress(Key.Down) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_open_menu_keeps_native_arrow_navigation_and_is_not_replaced",!handledArrow&&ReferenceEquals(menu,map.ContextMenu)&&menu.IsOpen&&selected.SetEquals(beforeSelection)&&focus==beforeFocus&&work==0) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(menu,map.ContextMenu) |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals(beforeSelection) |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_escape_closes_menu_and_preserves_selection",KeyPress(Key.Escape)&&!menu.IsOpen&&selected.SetEquals(beforeSelection)&&focus==beforeFocus&&work==0) |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Escape) |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals(beforeSelection) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Space,repeat:true) |
| 492 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_held_space_does_not_reopen_context_menu",!menu.IsOpen&&work==0) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Space) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.ToHashSet() |
| 493 | local-declaration | 지역 변수를 선언합니다: var kept=selected.ToHashSet(); |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: kept=selected.ToHashSet() |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_parent_escape_cancel_closes_menu_before_other_actions",map.TryCancelGesture()&&!map.ContextMenu!.IsOpen&&selected.SetEquals(kept)&&work==0) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.TryCancelGesture() |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.SetEquals(kept) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(at:initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0).Key) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.First(p=>p.CellNo==3&&p.Row==0&&p.Column==0) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left+r.Width/2,r.Top+r.Height/2) |
| 496 | local-declaration | 지역 변수를 선언합니다: var r=Slots(map)[focus!]; |
| 496 | local-declaration | 지역 변수를 선언합니다: var start=new Point(r.Left+r.Width/2,r.Top+r.Height/2); |
| 496 | variable-initializer | 변수의 초기값을 지정합니다: r=Slots(map)[focus!] |
| 496 | variable-initializer | 변수의 초기값을 지정합니다: start=new Point(r.Left+r.Width/2,r.Top+r.Height/2) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",start,ModifierKeys.None,1) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Right) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"CompletePointerGesture",start) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_selection_cancels_pending_cell_click_instead_of_navigating",focus==Point(3,0,1)&&navigation==0&&work==0) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3,0,1) |
| 499 | assignment | 값을 대상에 대입합니다: CellLayoutYDown=false |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(initial with{CellLayoutYDown=false}) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(p=>p.Key==focus) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 500 | local-declaration | 지역 변수를 선언합니다: var topPoint=state.Points.Single(p=>p.Key==focus); |
| 500 | local-declaration | 지역 변수를 선언합니다: var topY=Slots(map)[focus!].Top; |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: topPoint=state.Points.Single(p=>p.Key==focus) |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: topY=Slots(map)[focus!].Top |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_first_point_follows_flipped_visual_y_direction",topPoint.CellNo==8&&topPoint.Row==3&&Slots(map).Where(p=>!state.Points.Single(s=>s.Key==p.Key).IsMasked).All(p=>p.Value.Top>=topY-.001)) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).Where(p=>!state.Points.Single(s=>s.Key==p.Key).IsMasked).All(p=>p.Value.Top>=topY-.001) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).Where(p=>!state.Points.Single(s=>s.Key==p.Key).IsMasked) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(s=>s.Key==p.Key) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyPress(Key.Down) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_down_uses_visual_direction_after_y_flip",state.Points.Single(p=>p.Key==focus).Row==2&&navigation==0&&work==0) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(p=>p.Key==focus) |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 506 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 506 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>false |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(initial) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false} |
| 506 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(initial); |
| 506 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false}; |
| 506 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(initial) |
| 506 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false} |
| 507 | assignment | 값을 대상에 대입합니다: Width=1120 |
| 507 | assignment | 값을 대상에 대입합니다: Height=560 |
| 507 | assignment | 값을 대상에 대입합니다: Content=view |
| 507 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 507 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 507 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 507 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 507 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Show() |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 507 | local-declaration | 지역 변수를 선언합니다: var host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 507 | variable-initializer | 변수의 초기값을 지정합니다: host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",0) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 508 | local-declaration | 지역 변수를 선언합니다: var native=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 508 | variable-initializer | 변수의 초기값을 지정합니다: native=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 509 | assignment | 값을 대상에 대입합니다: RoutedEvent=Keyboard.PreviewKeyDownEvent |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyEventArgs(Keyboard.PrimaryDevice,PresentationSource.FromVisual(native)!,1,Key.Right){RoutedEvent=Keyboard.PreviewKeyDownEvent} |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationSource.FromVisual(native) |
| 509 | local-declaration | 지역 변수를 선언합니다: var keyboardArgs=new KeyEventArgs(Keyboard.PrimaryDevice,PresentationSource.FromVisual(native)!,1,Key.Right){RoutedEvent=Keyboard.PreviewKeyDownEvent}; |
| 509 | variable-initializer | 변수의 초기값을 지정합니다: keyboardArgs=new KeyEventArgs(Keyboard.PrimaryDevice,PresentationSource.FromVisual(native)!,1,Key.Right){RoutedEvent=Keyboard.PreviewKeyDownEvent} |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: native.RaiseEvent(keyboardArgs) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("map_keyboard_native_preview_event_selects_in_real_view_without_equipment_request",keyboardArgs.Handled&&Field<HashSet<string>>(view,"_selected").Count==1&&Field<int>(view,"_cell")==0&&fake.Calls.Count==0) |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view,"_selected") |
| 511 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMapKeyboardChecks"]
 N0["L412 foreach"]
 M -->|포함| N0
 N1["L412 if"]
 M -->|포함| N1
 N2["L413 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Publish` · L409–409

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L409-L409)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Publish() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 409 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(state,state.Points,visible,selected,focus,null,"level","keyboard-regression",true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Configure` · L416–417

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:416–417](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L416-L417)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Configure(Drilling.UI.Views.CManualInspectionUiSnapshot?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>?, string?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| next | Drilling.UI.Views.CManualInspectionUiSnapshot? | None | True / null |
| show | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? | None | True / null |
| at | string? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 417 | selected.Clear | resolved | void System.Collections.Generic.HashSet<string>.Clear() |
| 417 | selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 417 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:336 |
| 417 | Publish | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 417 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 417 | assignment | 값을 대상에 대입합니다: state=next??initial |
| 417 | assignment | 값을 대상에 대입합니다: visible=show??state.Points |
| 417 | assignment | 값을 대상에 대입합니다: focus=at |
| 417 | assignment | 값을 대상에 대입합니다: selections=0 |
| 417 | assignment | 값을 대상에 대입합니다: navigation=0 |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Clear() |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Add(at) |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Publish() |
| 417 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 417 | if | 조건에 따라 분기합니다: if (at is not null) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Configure"]
 N0["L417 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `KeyPress` · L418–419

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:418–419](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L418-L419)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool KeyPress(Key, ModifierKeys, bool) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | Key | None | False /  |
| mods | ModifierKeys | None | True / null |
| repeat | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 419 | Invoke | candidate | OverloadResolutionFailure |
| 419 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"HandleMapKey",key,mods,repeat) |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 419 | local-declaration | 지역 변수를 선언합니다: var handled=(bool)Invoke(map,"HandleMapKey",key,mods,repeat)!; |
| 419 | return | 호출자에게 값 또는 제어를 반환합니다: return handled; |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: handled=(bool)Invoke(map,"HandleMapKey",key,mods,repeat)! |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Point` · L420–420

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:420–420](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L420-L420)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Point(int, int, int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |
| row | int | None | False /  |
| col | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 420 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(p=>p.CellNo==cell&&p.Row==row&&p.Column==col) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunPersistentCellLabelChecks` · L515–566

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:515–566](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L515-L566)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunPersistentCellLabelChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 517 | OverviewSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 518 | Enumerable.Range(1,48).Select(number=> { var x=10+(number-1)%8*28d;var y=10+(number-1)/8*24d; var dx=number%7==0?new Vector(10,3):new Vector(12,0);var dy=number%7==0?new Vector(-2,8):new Vector(0,10); var a=new Point(x,y);var b=a+dx;var d=a+dy;var c=a+dx+dy; return new CManualInspectionUiCellLayout{CellNo=number,Enabled=number!=7,BoundaryMm=[new(a.… | unresolved | None |
| 518 | Enumerable.Range(1,48).Select | candidate | OverloadResolutionFailure |
| 518 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 521 | new Vector | unresolved | None |
| 521 | new Vector | unresolved | None |
| 521 | new Vector | unresolved | None |
| 521 | new Vector | unresolved | None |
| 522 | new Point | unresolved | None |
| 523 | new CManualInspectionUiCellLayout | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout.CManualInspectionUiCellLayout() · Drilling.UI/Views/CManualInspectionUiContract.cs:32 |
| 523 | new | candidate | OverloadResolutionFailure |
| 523 | new | candidate | OverloadResolutionFailure |
| 523 | new | candidate | OverloadResolutionFailure |
| 523 | new | candidate | OverloadResolutionFailure |
| 525 | cells.Select(cell=>seed with{Key="LABEL-C"+cell.CellNo,CellNo=cell.CellNo,HeadNo=1,Row=0,Column=0,IsMasked=!cell.Enabled}).ToArray | unresolved | None |
| 525 | cells.Select | unresolved | None |
| 526 | new CManualInspectionUiSnapshot | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 527 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:192 |
| 527 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 528 | navigation.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 529 | new Window | unresolved | None |
| 529 | host.Show | unresolved | None |
| 530 | map.Configure | candidate | OverloadResolutionFailure |
| 530 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 538 | Labels | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 538 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 538 | GeometryJson | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 539 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 539 | fitted.All | resolved | bool System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.All<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 539 | label.Text.Contains | resolved | bool string.Contains(string) |
| 539 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 540 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 540 | fitted.Single | resolved | (int Cell, Rect Rect, string Text, bool Enabled, double Font) System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Single<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 540 | text.Contains | resolved | bool string.Contains(string) |
| 541 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 541 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 541 | Labels | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 542 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 542 | small.All | resolved | bool System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.All<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 542 | Math.Abs | candidate | OverloadResolutionFailure |
| 542 | fitted.Single | resolved | (int Cell, Rect Rect, string Text, bool Enabled, double Font) System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Single<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 543 | Math.Abs | candidate | OverloadResolutionFailure |
| 543 | fitted.Single | resolved | (int Cell, Rect Rect, string Text, bool Enabled, double Font) System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Single<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 543 | Math.Abs | resolved | double System.Math.Abs(double) |
| 543 | fitted.Single | resolved | (int Cell, Rect Rect, string Text, bool Enabled, double Font) System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Single<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 544 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 544 | small.All | resolved | bool System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.All<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 545 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 545 | small.SelectMany((label,i)=>small.Skip(i+1).Select(other=>!label.Rect.IntersectsWith(other.Rect))).All | resolved | bool System.Collections.Generic.IEnumerable<>.All<>(System.Func<, bool>) |
| 545 | small.SelectMany | resolved | System.Collections.Generic.IEnumerable<> System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.SelectMany<(int Cell, Rect Rect, string Text, bool Enabled, double Font), >(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), int, System.Collections.Generic.IEnumerable<>>) |
| 545 | small.Skip(i+1).Select | resolved | System.Collections.Generic.IEnumerable<> System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Select<(int Cell, Rect Rect, string Text, bool Enabled, double Font), >(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), >) |
| 545 | small.Skip | resolved | System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)> System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Skip<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(int) |
| 545 | label.Rect.IntersectsWith | unresolved | None |
| 546 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 546 | small.All | candidate | OverloadResolutionFailure |
| 546 | Slots(map)["LABEL-C"+label.Cell].Contains | unresolved | None |
| 546 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 546 | new Rect | unresolved | None |
| 546 | new Point | unresolved | None |
| 546 | new Size | unresolved | None |
| 547 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 547 | geometry.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>>.All<System.Collections.Generic.KeyValuePair<string, Rect>>(System.Func<System.Collections.Generic.KeyValuePair<string, Rect>, bool>) |
| 547 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 547 | GeometryJson | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 548 | small.Single | resolved | (int Cell, Rect Rect, string Text, bool Enabled, double Font) System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Single<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 548 | new Point | unresolved | None |
| 549 | Invoke | candidate | OverloadResolutionFailure |
| 549 | Invoke | candidate | OverloadResolutionFailure |
| 549 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 550 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 550 | navigation.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 551 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 551 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 551 | Render | candidate | OverloadResolutionFailure |
| 551 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 552 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:344 |
| 552 | new Vector | unresolved | None |
| 552 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 552 | Labels | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 553 | zoomed.Where(item=>new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2))).ToArray | unresolved | None |
| 553 | zoomed.Where | candidate | OverloadResolutionFailure |
| 553 | new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains | unresolved | None |
| 553 | new Rect | unresolved | None |
| 553 | new Point | unresolved | None |
| 554 | onscreen.Where(item=>{var r=geometry["LABEL-C"+item.Cell];return new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3)));}).ToArray | unresolved | None |
| 554 | onscreen.Where | unresolved | None |
| 554 | new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains | unresolved | None |
| 554 | new Rect | unresolved | None |
| 554 | new Rect | unresolved | None |
| 554 | new Point | unresolved | None |
| 554 | new Size | unresolved | None |
| 555 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 555 | fullyShown.All | unresolved | None |
| 555 | fitted.Single | resolved | (int Cell, Rect Rect, string Text, bool Enabled, double Font) System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Single<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), bool>) |
| 556 | onscreen.All | unresolved | None |
| 557 | onscreen.All | unresolved | None |
| 557 | Invoke | candidate | OverloadResolutionFailure |
| 557 | new Point | unresolved | None |
| 558 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 558 | onscreen.All | unresolved | None |
| 558 | new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains | unresolved | None |
| 558 | new Rect | unresolved | None |
| 559 | onscreen.FirstOrDefault | unresolved | None |
| 560 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 560 | Invoke | candidate | OverloadResolutionFailure |
| 560 | new Point | unresolved | None |
| 561 | map.Configure | candidate | OverloadResolutionFailure |
| 561 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 562 | map.Configure | candidate | OverloadResolutionFailure |
| 562 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 563 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 563 | Labels | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 564 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 564 | small.Min | resolved | double System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Min<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), double>) |
| 564 | small.Max | resolved | double System.Collections.Generic.IEnumerable<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>.Max<(int Cell, Rect Rect, string Text, bool Enabled, double Font)>(System.Func<(int Cell, Rect Rect, string Text, bool Enabled, double Font), double>) |
| 565 | host.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverviewSnapshot() |
| 517 | local-declaration | 지역 변수를 선언합니다: var seed=OverviewSnapshot().Points[0]; |
| 517 | variable-initializer | 변수의 초기값을 지정합니다: seed=OverviewSnapshot().Points[0] |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,48) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,48).Select(number=> { var x=10+(number-1)%8*28d;var y=10+(number-1)/8*24d; var dx=number%7==0?new Vector(10,3):new Vector(12,0);var dy=number%7==0?new Vector(-2,8):new Vector(0,10); var a=new Point(x,y… |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,48).Select(number=> { var x=10+(number-1)%8*28d;var y=10+(number-1)/8*24d; var dx=number%7==0?new Vector(10,3):new Vector(12,0);var dy=number%7==0?new Vector(-2,8):new Vector(0,10); var a=new Point(x,y… |
| 518 | local-declaration | 지역 변수를 선언합니다: var cells=Enumerable.Range(1,48).Select(number=> { var x=10+(number-1)%8*28d;var y=10+(number-1)/8*24d; var dx=number%7==0?new Vector(10,3):new Vector(12,0);var dy=number%7==0?new Vector(-2,8):new Vector(0,10); var a=new Point(x,y |
| 518 | variable-initializer | 변수의 초기값을 지정합니다: cells=Enumerable.Range(1,48).Select(number=> { var x=10+(number-1)%8*28d;var y=10+(number-1)/8*24d; var dx=number%7==0?new Vector(10,3):new Vector(12,0);var dy=number%7==0?new Vector(-2,8):new Vector(0,10); var a=new Point(x,y);va |
| 520 | local-declaration | 지역 변수를 선언합니다: var x=10+(number-1)%8*28d; |
| 520 | local-declaration | 지역 변수를 선언합니다: var y=10+(number-1)/8*24d; |
| 520 | variable-initializer | 변수의 초기값을 지정합니다: x=10+(number-1)%8*28d |
| 520 | variable-initializer | 변수의 초기값을 지정합니다: y=10+(number-1)/8*24d |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(10,3) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(12,0) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-2,8) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(0,10) |
| 521 | conditional-expression | 조건에 따라 결과식을 선택합니다: number%7==0?new Vector(10,3):new Vector(12,0) |
| 521 | conditional-expression | 조건에 따라 결과식을 선택합니다: number%7==0?new Vector(-2,8):new Vector(0,10) |
| 521 | local-declaration | 지역 변수를 선언합니다: var dx=number%7==0?new Vector(10,3):new Vector(12,0); |
| 521 | local-declaration | 지역 변수를 선언합니다: var dy=number%7==0?new Vector(-2,8):new Vector(0,10); |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: dx=number%7==0?new Vector(10,3):new Vector(12,0) |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: dy=number%7==0?new Vector(-2,8):new Vector(0,10) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x,y) |
| 522 | local-declaration | 지역 변수를 선언합니다: var a=new Point(x,y); |
| 522 | local-declaration | 지역 변수를 선언합니다: var b=a+dx; |
| 522 | local-declaration | 지역 변수를 선언합니다: var d=a+dy; |
| 522 | local-declaration | 지역 변수를 선언합니다: var c=a+dx+dy; |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: a=new Point(x,y) |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: b=a+dx |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: d=a+dy |
| 522 | variable-initializer | 변수의 초기값을 지정합니다: c=a+dx+dy |
| 523 | assignment | 값을 대상에 대입합니다: CellNo=number |
| 523 | assignment | 값을 대상에 대입합니다: Enabled=number!=7 |
| 523 | assignment | 값을 대상에 대입합니다: BoundaryMm=[new(a.X,a.Y),new(b.X,b.Y),new(c.X,c.Y),new(d.X,d.Y)] |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiCellLayout{CellNo=number,Enabled=number!=7,BoundaryMm=[new(a.X,a.Y),new(b.X,b.Y),new(c.X,c.Y),new(d.X,d.Y)]} |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(a.X,a.Y) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(b.X,b.Y) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(c.X,c.Y) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(d.X,d.Y) |
| 523 | return | 호출자에게 값 또는 제어를 반환합니다: return new CManualInspectionUiCellLayout{CellNo=number,Enabled=number!=7,BoundaryMm=[new(a.X,a.Y),new(b.X,b.Y),new(c.X,c.Y),new(d.X,d.Y)]}; |
| 525 | assignment | 값을 대상에 대입합니다: Key="LABEL-C"+cell.CellNo |
| 525 | assignment | 값을 대상에 대입합니다: CellNo=cell.CellNo |
| 525 | assignment | 값을 대상에 대입합니다: HeadNo=1 |
| 525 | assignment | 값을 대상에 대입합니다: Row=0 |
| 525 | assignment | 값을 대상에 대입합니다: Column=0 |
| 525 | assignment | 값을 대상에 대입합니다: IsMasked=!cell.Enabled |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(cell=>seed with{Key="LABEL-C"+cell.CellNo,CellNo=cell.CellNo,HeadNo=1,Row=0,Column=0,IsMasked=!cell.Enabled}).ToArray() |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Select(cell=>seed with{Key="LABEL-C"+cell.CellNo,CellNo=cell.CellNo,HeadNo=1,Row=0,Column=0,IsMasked=!cell.Enabled}) |
| 525 | local-declaration | 지역 변수를 선언합니다: var points=cells.Select(cell=>seed with{Key="LABEL-C"+cell.CellNo,CellNo=cell.CellNo,HeadNo=1,Row=0,Column=0,IsMasked=!cell.Enabled}).ToArray(); |
| 525 | variable-initializer | 변수의 초기값을 지정합니다: points=cells.Select(cell=>seed with{Key="LABEL-C"+cell.CellNo,CellNo=cell.CellNo,HeadNo=1,Row=0,Column=0,IsMasked=!cell.Enabled}).ToArray() |
| 526 | assignment | 값을 대상에 대입합니다: Version=3001 |
| 526 | assignment | 값을 대상에 대입합니다: RecipeId="SYNTHETIC-LABELS" |
| 526 | assignment | 값을 대상에 대입합니다: RunId="NO-DEVICE" |
| 526 | assignment | 값을 대상에 대입합니다: GlassWidthMm=240 |
| 526 | assignment | 값을 대상에 대입합니다: GlassHeightMm=160 |
| 526 | assignment | 값을 대상에 대입합니다: CellLayoutYDown=true |
| 526 | assignment | 값을 대상에 대입합니다: CellLayouts=cells |
| 526 | assignment | 값을 대상에 대입합니다: Points=points |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiSnapshot{Version=3001,RecipeId="SYNTHETIC-LABELS",RunId="NO-DEVICE",GlassWidthMm=240,GlassHeightMm=160,CellLayoutYDown=true,CellLayouts=cells,Points=points} |
| 526 | local-declaration | 지역 변수를 선언합니다: var snapshot=new CManualInspectionUiSnapshot{Version=3001,RecipeId="SYNTHETIC-LABELS",RunId="NO-DEVICE",GlassWidthMm=240,GlassHeightMm=160,CellLayoutYDown=true,CellLayouts=cells,Points=points}; |
| 526 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=new CManualInspectionUiSnapshot{Version=3001,RecipeId="SYNTHETIC-LABELS",RunId="NO-DEVICE",GlassWidthMm=240,GlassHeightMm=160,CellLayoutYDown=true,CellLayouts=cells,Points=points} |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 527 | local-declaration | 지역 변수를 선언합니다: var map=new CManualInspectionMapControl(); |
| 527 | local-declaration | 지역 변수를 선언합니다: var navigation=new List<int>(); |
| 527 | local-declaration | 지역 변수를 선언합니다: var selection=0; |
| 527 | local-declaration | 지역 변수를 선언합니다: var work=0; |
| 527 | variable-initializer | 변수의 초기값을 지정합니다: map=new CManualInspectionMapControl() |
| 527 | variable-initializer | 변수의 초기값을 지정합니다: navigation=new List<int>() |
| 527 | variable-initializer | 변수의 초기값을 지정합니다: selection=0 |
| 527 | variable-initializer | 변수의 초기값을 지정합니다: work=0 |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.Add(cell) |
| 528 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.CellRequested+=(_,cell)=>navigation.Add(cell) |
| 528 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.SelectionRequested+=(_,_)=>selection++ |
| 528 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested+=(_,_)=>work++ |
| 529 | assignment | 값을 대상에 대입합니다: Width=1000 |
| 529 | assignment | 값을 대상에 대입합니다: Height=700 |
| 529 | assignment | 값을 대상에 대입합니다: Content=map |
| 529 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 529 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 529 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 529 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 529 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1000,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Show() |
| 529 | local-declaration | 지역 변수를 선언합니다: var host=new Window{Width=1000,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 529 | variable-initializer | 변수의 초기값을 지정합니다: host=new Window{Width=1000,Height=700,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(snapshot,points,points,[],null,null,"level","cell-labels",true) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Labels() |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeometryJson() |
| 538 | local-declaration | 지역 변수를 선언합니다: var fitted=Labels(); |
| 538 | local-declaration | 지역 변수를 선언합니다: var geometry=Slots(map); |
| 538 | local-declaration | 지역 변수를 선언합니다: var original=GeometryJson(); |
| 538 | variable-initializer | 변수의 초기값을 지정합니다: fitted=Labels() |
| 538 | variable-initializer | 변수의 초기값을 지정합니다: geometry=Slots(map) |
| 538 | variable-initializer | 변수의 초기값을 지정합니다: original=GeometryJson() |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_every_cell_has_persistent_number_without_hover",fitted.Length==48&&fitted.All(label=>label.Text.Contains("Cell "+label.Cell))&&Field<string?>(map,"_hoverKey") is null) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fitted.All(label=>label.Text.Contains("Cell "+label.Cell)) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.Text.Contains("Cell "+label.Cell) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_hoverKey") |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_cell_labels_distinguish_disabled_cells",fitted.Single(label=>label.Cell==7) is{Enabled:false,Text:var text}&&text.Contains("미사용")) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fitted.Single(label=>label.Cell==7) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("미사용") |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(.4,default) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Labels() |
| 541 | local-declaration | 지역 변수를 선언합니다: var small=Labels(); |
| 541 | variable-initializer | 변수의 초기값을 지정합니다: small=Labels() |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(label.Rect.Width/fitted.Single(old=>old.Cell==label.Cell).Rect.Width-.4) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fitted.Single(old=>old.Cell==label.Cell) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_small_cells_scale_label_dimensions_and_font_with_zoom",small.Length==48&&small.All(label=>Math.Abs(label.Rect.Width/fitted.Single(old=>old.Cell==label.Cell).Rect.Width-.4)<1e-8 &&Math.Abs(label.Rect.Height… |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.All(label=>Math.Abs(label.Rect.Width/fitted.Single(old=>old.Cell==label.Cell).Rect.Width-.4)<1e-8 &&Math.Abs(label.Rect.Height/fitted.Single(old=>old.Cell==label.Cell).Rect.Height-.4)<1e-8&&Math.Abs(label.Font/fitt… |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(label.Rect.Height/fitted.Single(old=>old.Cell==label.Cell).Rect.Height-.4) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fitted.Single(old=>old.Cell==label.Cell) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(label.Font/fitted.Single(old=>old.Cell==label.Cell).Font-.4) |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fitted.Single(old=>old.Cell==label.Cell) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_tiny_cell_labels_have_no_fixed_badge_minimum",small.All(label=>label.Rect.Width<65&&label.Rect.Height<21&&label.Font>0)) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.All(label=>label.Rect.Width<65&&label.Rect.Height<21&&label.Font>0) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_dense_cell_labels_do_not_overlap",small.SelectMany((label,i)=>small.Skip(i+1).Select(other=>!label.Rect.IntersectsWith(other.Rect))).All(value=>value)) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.SelectMany((label,i)=>small.Skip(i+1).Select(other=>!label.Rect.IntersectsWith(other.Rect))).All(value=>value) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.SelectMany((label,i)=>small.Skip(i+1).Select(other=>!label.Rect.IntersectsWith(other.Rect))) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.Skip(i+1).Select(other=>!label.Rect.IntersectsWith(other.Rect)) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.Skip(i+1) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.Rect.IntersectsWith(other.Rect) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_dense_cell_labels_stay_in_their_own_cell_bounds",small.All(label=>Slots(map)["LABEL-C"+label.Cell].Contains(new Rect(new Point(label.Rect.Left/.4,label.Rect.Top/.4),new Size(label.Rect.Width/.4,label.Rect.… |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.All(label=>Slots(map)["LABEL-C"+label.Cell].Contains(new Rect(new Point(label.Rect.Left/.4,label.Rect.Top/.4),new Size(label.Rect.Width/.4,label.Rect.Height/.4)))) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map)["LABEL-C"+label.Cell].Contains(new Rect(new Point(label.Rect.Left/.4,label.Rect.Top/.4),new Size(label.Rect.Width/.4,label.Rect.Height/.4))) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(label.Rect.Left/.4,label.Rect.Top/.4),new Size(label.Rect.Width/.4,label.Rect.Height/.4)) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(label.Rect.Left/.4,label.Rect.Top/.4) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(label.Rect.Width/.4,label.Rect.Height/.4) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_label_collision_avoidance_never_moves_real_cell_or_point_geometry",geometry.All(pair=>Slots(map)[pair.Key]==pair.Value)&&GeometryJson()==original) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.All(pair=>Slots(map)[pair.Key]==pair.Value) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GeometryJson() |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.Single(item=>item.Cell==37) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(clickedLabel.Rect.Left+clickedLabel.Rect.Width/2,clickedLabel.Rect.Top+clickedLabel.Rect.Height/2) |
| 548 | local-declaration | 지역 변수를 선언합니다: var clickedLabel=small.Single(item=>item.Cell==37); |
| 548 | local-declaration | 지역 변수를 선언합니다: var at=new Point(clickedLabel.Rect.Left+clickedLabel.Rect.Width/2,clickedLabel.Rect.Top+clickedLabel.Rect.Height/2); |
| 548 | variable-initializer | 변수의 초기값을 지정합니다: clickedLabel=small.Single(item=>item.Cell==37) |
| 548 | variable-initializer | 변수의 초기값을 지정합니다: at=new Point(clickedLabel.Rect.Left+clickedLabel.Rect.Width/2,clickedLabel.Rect.Top+clickedLabel.Rect.Height/2) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",at,ModifierKeys.None,1) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"CompletePointerGesture",at) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_scaled_label_still_enters_its_named_cell",navigation.SequenceEqual([37])&&selection==0&&work==0) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: navigation.SequenceEqual([37]) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(map,"cell-labels-48-small-"+theme.ToLowerInvariant()+".png") |
| 551 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 551 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(3,new Vector(-450,-400)) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(-450,-400) |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 552 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Labels() |
| 552 | local-declaration | 지역 변수를 선언합니다: var zoomed=Labels(); |
| 552 | variable-initializer | 변수의 초기값을 지정합니다: zoomed=Labels() |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: zoomed.Where(item=>new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2))).ToArray() |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: zoomed.Where(item=>new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2))) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2)) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,map.ActualWidth,map.ActualHeight) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2) |
| 553 | local-declaration | 지역 변수를 선언합니다: var onscreen=zoomed.Where(item=>new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2))).ToArray(); |
| 553 | variable-initializer | 변수의 초기값을 지정합니다: onscreen=zoomed.Where(item=>new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2))).ToArray() |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: onscreen.Where(item=>{var r=geometry["LABEL-C"+item.Cell];return new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3)));}).ToArray() |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: onscreen.Where(item=>{var r=geometry["LABEL-C"+item.Cell];return new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3)));}) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3))) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,map.ActualWidth,map.ActualHeight) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3)) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(r.Left*3-450,r.Top*3-400) |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(r.Width*3,r.Height*3) |
| 554 | local-declaration | 지역 변수를 선언합니다: var fullyShown=onscreen.Where(item=>{var r=geometry["LABEL-C"+item.Cell];return new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3)));}).ToArray(); |
| 554 | local-declaration | 지역 변수를 선언합니다: var r=geometry["LABEL-C"+item.Cell]; |
| 554 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3))); |
| 554 | variable-initializer | 변수의 초기값을 지정합니다: fullyShown=onscreen.Where(item=>{var r=geometry["LABEL-C"+item.Cell];return new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(new Rect(new Point(r.Left*3-450,r.Top*3-400),new Size(r.Width*3,r.Height*3)));}).ToArray() |
| 554 | variable-initializer | 변수의 초기값을 지정합니다: r=geometry["LABEL-C"+item.Cell] |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fullyShown.All(item=>item.Font>fitted.Single(old=>old.Cell==item.Cell).Font) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fitted.Single(old=>old.Cell==item.Cell) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_zoomed_cell_labels_expand_and_keep_click_identity",fullyShown.Length>0&&fullyShown.All(item=>item.Font>fitted.Single(old=>old.Cell==item.Cell).Font) &&onscreen.All(item=>item.Font>0&&item.Font<=22) &&onscr… |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: onscreen.All(item=>item.Font>0&&item.Font<=22) |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: onscreen.All(item=>(int?)Invoke(map,"HitOverviewCell",new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2))==item.Cell) |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"HitOverviewCell",new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2)) |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(item.Rect.Left+item.Rect.Width/2,item.Rect.Top+item.Rect.Height/2) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_partially_visible_cell_labels_fit_inside_viewport_without_floating_outside_cell",onscreen.Length>fullyShown.Length&&onscreen.All(item=>new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(item.Rect))) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: onscreen.All(item=>new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(item.Rect)) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,map.ActualWidth,map.ActualHeight).Contains(item.Rect) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0,0,map.ActualWidth,map.ActualHeight) |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: onscreen.FirstOrDefault(item=>item.Cell%7==0) |
| 559 | local-declaration | 지역 변수를 선언합니다: var rotatedLabel=onscreen.FirstOrDefault(item=>item.Cell%7==0); |
| 559 | variable-initializer | 변수의 초기값을 지정합니다: rotatedLabel=onscreen.FirstOrDefault(item=>item.Cell%7==0) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_rotated_cell_label_hit_stays_in_its_actual_polygon",rotatedLabel.Cell>0&&(int?)Invoke(map,"HitOverviewCell",new Point(rotatedLabel.Rect.Left+rotatedLabel.Rect.Width/2,rotatedLabel.Rect.Top+rotatedLabel.Rec… |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"HitOverviewCell",new Point(rotatedLabel.Rect.Left+rotatedLabel.Rect.Width/2,rotatedLabel.Rect.Top+rotatedLabel.Rect.Height/2)) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(rotatedLabel.Rect.Left+rotatedLabel.Rect.Width/2,rotatedLabel.Rect.Top+rotatedLabel.Rect.Height/2) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(snapshot,points,points,[],null,null,"level","cell-labels-fallback",true) |
| 561 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 562 | assignment | 값을 대상에 대입합니다: CellLayouts=[] |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(snapshot with{CellLayouts=[]},points,points,[],null,null,"level","cell-labels-fallback",true) |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_logical_fallback_also_keeps_all_cell_numbers",Labels().Length==48) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Labels() |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="cell-relative-labels",cellCount=48,zoom=.4,fontRangeDip=new{Minimum=small.Min(label=>label.Font),Maximum=small.Max(label=>label.Font)},fixedBadgeMinimum=false,physicalGeometryUnchanged=true}) |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.Min(label=>label.Font) |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: small.Max(label=>label.Font) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunPersistentCellLabelChecks"]
 N0["L551 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Labels` · L531–536

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:531–536](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L531-L536)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (int Cell, Rect Rect, string Text, bool Enabled, double Font)[] Labels() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | (int Cell, Rect Rect, string Text, bool Enabled, double Font)[] |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 531 | Field<IList>(map,"_cellLabels").Cast<object>().Select(label=> ((int)label.GetType().GetProperty("CellNo")!.GetValue(label)!, (Rect)label.GetType().GetProperty("Bounds")!.GetValue(label)!, (string)label.GetType().GetProperty("Text")!.GetValue(label)!, (bool)label.GetType().GetProperty("Enabled")!.GetValue(label)!, (double)label.GetType().GetProperty… | unresolved | None |
| 531 | Field<IList>(map,"_cellLabels").Cast<object>().Select | candidate | OverloadResolutionFailure |
| 531 | Field<IList>(map,"_cellLabels").Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 531 | Field<IList> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 532 | label.GetType().GetProperty("CellNo")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 532 | label.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 532 | label.GetType | resolved | System.Type object.GetType() |
| 533 | label.GetType().GetProperty("Bounds")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 533 | label.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 533 | label.GetType | resolved | System.Type object.GetType() |
| 534 | label.GetType().GetProperty("Text")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 534 | label.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 534 | label.GetType | resolved | System.Type object.GetType() |
| 535 | label.GetType().GetProperty("Enabled")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 535 | label.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 535 | label.GetType | resolved | System.Type object.GetType() |
| 536 | label.GetType().GetProperty("FontSize")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 536 | label.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 536 | label.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IList>(map,"_cellLabels").Cast<object>() |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IList>(map,"_cellLabels") |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IList>(map,"_cellLabels").Cast<object>().Select(label=> ((int)label.GetType().GetProperty("CellNo")!.GetValue(label)!, (Rect)label.GetType().GetProperty("Bounds")!.GetValue(label)!, (string)label.GetType().GetPrope… |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IList>(map,"_cellLabels").Cast<object>().Select(label=> ((int)label.GetType().GetProperty("CellNo")!.GetValue(label)!, (Rect)label.GetType().GetProperty("Bounds")!.GetValue(label)!, (string)label.GetType().GetPrope… |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("CellNo")!.GetValue(label) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("CellNo") |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType() |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("Bounds")!.GetValue(label) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("Bounds") |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType() |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("Text")!.GetValue(label) |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("Text") |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType() |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("Enabled")!.GetValue(label) |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("Enabled") |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType() |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("FontSize")!.GetValue(label) |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType().GetProperty("FontSize") |
| 536 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: label.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `GeometryJson` · L537–537

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:537–537](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L537-L537)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string GeometryJson() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 537 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Points, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> CellLayouts, double GlassWidthMm, double GlassHeightMm, bool CellLayoutYDown>>(<anonymous type: System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint> Points, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiCellLayout> CellLayouts, double GlassWidthMm, double GlassHeightMm, bool CellLayoutYDown>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{snapshot.Points,snapshot.CellLayouts,snapshot.GlassWidthMm,snapshot.GlassHeightMm,snapshot.CellLayoutYDown}) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunMeasurementBlinkChecks` · L567–624

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:567–624](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L567-L624)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunMeasurementBlinkChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 569 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 569 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 570 | OverviewSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 570 | originalState.Points.Where(p=>p.CellNo==3).Take(4).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 570 | originalState.Points.Where(p=>p.CellNo==3).Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 570 | originalState.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 571 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 571 | originalState.CellLayouts.Where(cell=>cell.CellNo==3).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 571 | originalState.CellLayouts.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Where<Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, bool>) |
| 572 | new CManualInspectionMapControl | resolved | Drilling.UI.Views.CManualInspectionMapControl.CManualInspectionMapControl() · Drilling.UI/Views/CManualInspectionMapControl.cs:192 |
| 574 | new Window | unresolved | None |
| 574 | host.Show | unresolved | None |
| 577 | Field<DispatcherTimer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 580 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 581 | Test | candidate | OverloadResolutionFailure |
| 581 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 581 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 582 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 583 | Test | candidate | OverloadResolutionFailure |
| 583 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 583 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 583 | Keys().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 583 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 584 | System.Diagnostics.Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 585 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 585 | Thread.Sleep | resolved | void System.Threading.Thread.Sleep(int) |
| 585 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 586 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 587 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 588 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 588 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 588 | Keys().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 588 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 589 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 589 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 590 | Test | candidate | OverloadResolutionFailure |
| 590 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 590 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 591 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 592 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 592 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 593 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 593 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 593 | Render | candidate | OverloadResolutionFailure |
| 594 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 594 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 594 | Render | candidate | OverloadResolutionFailure |
| 595 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 595 | File.ReadAllBytes(Path.Combine(_output,"measurement-blink-on-dark.png")).SequenceEqual | unresolved | None |
| 595 | File.ReadAllBytes | unresolved | None |
| 595 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 595 | File.ReadAllBytes | unresolved | None |
| 595 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 596 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 597 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 598 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 598 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 598 | Keys().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 598 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 599 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 599 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 600 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 600 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 600 | Keys().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 600 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 601 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 602 | Test | candidate | OverloadResolutionFailure |
| 602 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 602 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 603 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 604 | Test | candidate | OverloadResolutionFailure |
| 604 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 605 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 606 | Test | candidate | OverloadResolutionFailure |
| 606 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 607 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 607 | points.Where(p=>p.Key!=points[0].Key).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 607 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 608 | Test | candidate | OverloadResolutionFailure |
| 608 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 609 | points.Select(p=>p.Key==points[0].Key?p with{IsMasked=true}:p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 609 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 609 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 610 | Test | candidate | OverloadResolutionFailure |
| 610 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 611 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 611 | active.CellLayouts.Select(cell=>cell with{Enabled=false}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiCellLayout[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.ToArray<Drilling.UI.Views.CManualInspectionUiCellLayout>() |
| 611 | active.CellLayouts.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCellLayout>.Select<Drilling.UI.Views.CManualInspectionUiCellLayout, Drilling.UI.Views.CManualInspectionUiCellLayout>(System.Func<Drilling.UI.Views.CManualInspectionUiCellLayout, Drilling.UI.Views.CManualInspectionUiCellLayout>) |
| 612 | Test | candidate | OverloadResolutionFailure |
| 612 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 613 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 613 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 614 | Test | candidate | OverloadResolutionFailure |
| 614 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 615 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 615 | Test | candidate | OverloadResolutionFailure |
| 615 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 616 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 616 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 617 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 617 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 618 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 618 | Test | candidate | OverloadResolutionFailure |
| 618 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 619 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 619 | Test | candidate | OverloadResolutionFailure |
| 619 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 620 | Configure | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 621 | Test | candidate | OverloadResolutionFailure |
| 621 | Phase | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 621 | Keys | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 621 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.UI.Views.CManualInspectionUiPoint[]>(Drilling.UI.Views.CManualInspectionUiPoint[], System.Text.Json.JsonSerializerOptions?) |
| 622 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 623 | host.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 569 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverviewSnapshot() |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalState.Points.Where(p=>p.CellNo==3).Take(4).ToArray() |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalState.Points.Where(p=>p.CellNo==3).Take(4) |
| 570 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalState.Points.Where(p=>p.CellNo==3) |
| 570 | local-declaration | 지역 변수를 선언합니다: var originalState=OverviewSnapshot(); |
| 570 | local-declaration | 지역 변수를 선언합니다: var points=originalState.Points.Where(p=>p.CellNo==3).Take(4).ToArray(); |
| 570 | variable-initializer | 변수의 초기값을 지정합니다: originalState=OverviewSnapshot() |
| 570 | variable-initializer | 변수의 초기값을 지정합니다: points=originalState.Points.Where(p=>p.CellNo==3).Take(4).ToArray() |
| 571 | assignment | 값을 대상에 대입합니다: Points=points |
| 571 | assignment | 값을 대상에 대입합니다: CellLayouts=originalState.CellLayouts.Where(cell=>cell.CellNo==3).ToArray() |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalState.CellLayouts.Where(cell=>cell.CellNo==3).ToArray() |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalState.CellLayouts.Where(cell=>cell.CellNo==3) |
| 571 | local-declaration | 지역 변수를 선언합니다: var original=JsonSerializer.Serialize(points); |
| 571 | local-declaration | 지역 변수를 선언합니다: var state=originalState with{Points=points,CellLayouts=originalState.CellLayouts.Where(cell=>cell.CellNo==3).ToArray()}; |
| 571 | variable-initializer | 변수의 초기값을 지정합니다: original=JsonSerializer.Serialize(points) |
| 571 | variable-initializer | 변수의 초기값을 지정합니다: state=originalState with{Points=points,CellLayouts=originalState.CellLayouts.Where(cell=>cell.CellNo==3).ToArray()} |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionMapControl() |
| 572 | local-declaration | 지역 변수를 선언합니다: var map=new CManualInspectionMapControl(); |
| 572 | local-declaration | 지역 변수를 선언합니다: var selections=0; |
| 572 | local-declaration | 지역 변수를 선언합니다: var work=0; |
| 572 | local-declaration | 지역 변수를 선언합니다: var navigation=0; |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: map=new CManualInspectionMapControl() |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: selections=0 |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: work=0 |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: navigation=0 |
| 573 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.SelectionRequested+=(_,_)=>selections++ |
| 573 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.OperationRequested+=(_,_)=>work++ |
| 573 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.CellRequested+=(_,_)=>navigation++ |
| 574 | assignment | 값을 대상에 대입합니다: Width=800 |
| 574 | assignment | 값을 대상에 대입합니다: Height=550 |
| 574 | assignment | 값을 대상에 대입합니다: Content=map |
| 574 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 574 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 574 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 574 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 574 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=800,Height=550,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Show() |
| 574 | local-declaration | 지역 변수를 선언합니다: var host=new Window{Width=800,Height=550,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: host=new Window{Width=800,Height=550,Content=map,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<DispatcherTimer>(map,"_measurementBlinkTimer") |
| 577 | local-declaration | 지역 변수를 선언합니다: var timer=Field<DispatcherTimer>(map,"_measurementBlinkTimer"); |
| 577 | variable-initializer | 변수의 초기값을 지정합니다: timer=Field<DispatcherTimer>(map,"_measurementBlinkTimer") |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_idle_last_measured_point_is_not_an_active_target",!timer.IsEnabled&&!Phase()&&Keys().Count==0) |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 582 | assignment | 값을 대상에 대입합니다: IsBusy=true |
| 582 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=true |
| 582 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKey=points[0].Key |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active) |
| 582 | local-declaration | 지역 변수를 선언합니다: var active=state with{IsBusy=true,IsMeasurementInProgress=true,ActiveMeasurementPointKey=points[0].Key}; |
| 582 | variable-initializer | 변수의 초기값을 지정합니다: active=state with{IsBusy=true,IsMeasurementInProgress=true,ActiveMeasurementPointKey=points[0].Key} |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_inflight_point_starts_immediately_on_half_second_timer",timer.IsEnabled&&Phase()&&timer.Interval==TimeSpan.FromMilliseconds(500)&&Keys().SetEquals([points[0].Key])) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys().SetEquals([points[0].Key]) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Stopwatch.StartNew() |
| 584 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: timer.Tick+=(_,_)=>ticks++ |
| 584 | local-declaration | 지역 변수를 선언합니다: var ticks=0; |
| 584 | local-declaration | 지역 변수를 선언합니다: var watch=System.Diagnostics.Stopwatch.StartNew(); |
| 584 | variable-initializer | 변수의 초기값을 지정합니다: ticks=0 |
| 584 | variable-initializer | 변수의 초기값을 지정합니다: watch=System.Diagnostics.Stopwatch.StartNew() |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Thread.Sleep(10) |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 585 | while | 조건을 먼저 확인하며 반복합니다: while (ticks==0&&watch.Elapsed<TimeSpan.FromSeconds(2)) |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_actual_dispatcher_timer_advances_without_equipment_poll",ticks>0) |
| 587 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKey=points[1].Key |
| 587 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active with{ActiveMeasurementPointKey=points[1].Key}) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_new_target_resets_phase_to_on",Phase()&&Keys().SetEquals([points[1].Key])) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys().SetEquals([points[1].Key]) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceMeasurementBlink") |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_tick_changes_only_overlay_phase",!Phase()&&timer.IsEnabled&&JsonSerializer.Serialize(points)==original&&work==0&&selections==0&&navigation==0) |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points) |
| 591 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 591 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state with{Version=state.Version+1}) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_same_target_progress_refresh_does_not_restart_phase",!Phase()) |
| 592 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceMeasurementBlink") |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 593 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(map,"measurement-blink-on-dark.png") |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceMeasurementBlink") |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 594 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(map,"measurement-blink-off-dark.png") |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_output,"measurement-blink-on-dark.png")).SequenceEqual(File.ReadAllBytes(Path.Combine(_output,"measurement-blink-off-dark.png"))) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_output,"measurement-blink-on-dark.png")) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"measurement-blink-on-dark.png") |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_output,"measurement-blink-off-dark.png")) |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"measurement-blink-off-dark.png") |
| 595 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_on_off_render_differs_while_ng_and_raw_values_remain",!File.ReadAllBytes(Path.Combine(_output,"measurement-blink-on-dark.png")).SequenceEqual(File.ReadAllBytes(Path.Combine(_output,"measurement-bl… |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points) |
| 597 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKey=points[3].Key |
| 597 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKeys=[points[0].Key,points[1].Key] |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state with{ActiveMeasurementPointKey=points[3].Key,ActiveMeasurementPointKeys=[points[0].Key,points[1].Key]}) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_confirmed_batch_keys_take_precedence_over_single_key",Phase()&&Keys().SetEquals([points[0].Key,points[1].Key])) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys().SetEquals([points[0].Key,points[1].Key]) |
| 598 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 599 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKeys=[points[1].Key,points[0].Key] |
| 599 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceMeasurementBlink") |
| 599 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state with{ActiveMeasurementPointKeys=[points[1].Key,points[0].Key],Version=state.Version+1}) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_batch_order_changes_preserve_phase",!Phase()&&Keys().SetEquals([points[0].Key,points[1].Key])) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys().SetEquals([points[0].Key,points[1].Key]) |
| 600 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 601 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=false |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(state with{IsMeasurementInProgress=false}) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_move_or_save_busy_without_measurement_stops_timer",!timer.IsEnabled&&!Phase()&&Keys().Count==0) |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 603 | assignment | 값을 대상에 대입합니다: IsBusy=false |
| 603 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active with{IsBusy=false}) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_finished_operation_never_keeps_old_target_lit",!timer.IsEnabled&&!Phase()) |
| 604 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 605 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKey="DOES-NOT-EXIST" |
| 605 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active with{ActiveMeasurementPointKey="DOES-NOT-EXIST"}) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_unknown_key_does_not_start_timer",!timer.IsEnabled&&Keys().Count==0) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active,points.Where(p=>p.Key!=points[0].Key).ToArray()) |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(p=>p.Key!=points[0].Key).ToArray() |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where(p=>p.Key!=points[0].Key) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_filtered_out_target_does_not_mark_another_point",!timer.IsEnabled&&Keys().Count==0) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 609 | assignment | 값을 대상에 대입합니다: IsMasked=true |
| 609 | assignment | 값을 대상에 대입합니다: Points=masked |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p.Key==points[0].Key?p with{IsMasked=true}:p).ToArray() |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select(p=>p.Key==points[0].Key?p with{IsMasked=true}:p) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active with{Points=masked}) |
| 609 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==points[0].Key?p with{IsMasked=true}:p |
| 609 | local-declaration | 지역 변수를 선언합니다: var masked=points.Select(p=>p.Key==points[0].Key?p with{IsMasked=true}:p).ToArray(); |
| 609 | variable-initializer | 변수의 초기값을 지정합니다: masked=points.Select(p=>p.Key==points[0].Key?p with{IsMasked=true}:p).ToArray() |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_latest_masking_status_blocks_cached_slot_target",!timer.IsEnabled&&Keys().Count==0) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 611 | assignment | 값을 대상에 대입합니다: CellLayouts=active.CellLayouts.Select(cell=>cell with{Enabled=false}).ToArray() |
| 611 | assignment | 값을 대상에 대입합니다: Enabled=false |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active with{CellLayouts=active.CellLayouts.Select(cell=>cell with{Enabled=false}).ToArray()}) |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.CellLayouts.Select(cell=>cell with{Enabled=false}).ToArray() |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: active.CellLayouts.Select(cell=>cell with{Enabled=false}) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_disabled_cell_does_not_get_active_target_overlay",!timer.IsEnabled&&Keys().Count==0) |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 613 | assignment | 값을 대상에 대입합니다: map.Visibility=Visibility.Hidden |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_hidden_surface_stops_timer",!timer.IsEnabled&&!Phase()) |
| 614 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 615 | assignment | 값을 대상에 대입합니다: map.Visibility=Visibility.Visible |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_visible_surface_restarts_only_current_confirmed_target",timer.IsEnabled&&Phase()) |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 616 | assignment | 값을 대상에 대입합니다: RunId="OTHER-RUN" |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceMeasurementBlink") |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(active with{RunId="OTHER-RUN"}) |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_new_frame_does_not_reuse_previous_phase",Phase()) |
| 617 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 618 | assignment | 값을 대상에 대입합니다: host.Content=null |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_unload_stops_dispatcher_timer",!timer.IsEnabled&&!Phase()) |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 619 | assignment | 값을 대상에 대입합니다: host.Content=map |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_reload_restores_live_target_without_changing_selection",timer.IsEnabled&&Phase()&&work==0&&selections==0&&navigation==0) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 620 | assignment | 값을 대상에 대입합니다: Points=points |
| 620 | assignment | 값을 대상에 대입합니다: CellLayouts=state.CellLayouts |
| 620 | assignment | 값을 대상에 대입합니다: IsBusy=false |
| 620 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=false |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Configure(originalState with{Points=points,CellLayouts=state.CellLayouts,IsBusy=false,IsMeasurementInProgress=false}) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_blink_stop_or_completion_clears_active_keys_and_preserves_data",!timer.IsEnabled&&!Phase()&&Keys().Count==0&&JsonSerializer.Serialize(points)==original) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Phase() |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Keys() |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(points) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="measurement-blink",timerMilliseconds=500,actualTickObserved=ticks>0,confirmedTargetsOnly=true,selectionOrEquipmentRequests=work+selections+navigation,rawUnchanged=true}) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMeasurementBlinkChecks"]
 N0["L585 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Configure` · L575–576

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:575–576](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L575-L576)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |
| visible | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 576 | map.Configure | resolved | void Drilling.UI.Views.CManualInspectionMapControl.Configure(Drilling.UI.Views.CManualInspectionUiSnapshot, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Collections.Generic.IEnumerable<string>, string?, string?, string, string, bool, bool, bool, bool, bool, System.Collections.Generic.IEnumerable<string>?) · Drilling.UI/Views/CManualInspectionMapControl.cs:229 |
| 576 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 576 | assignment | 값을 대상에 대입합니다: state=value |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.Configure(value,value.Points,visible??value.Points,[points[2].Key],points[2].Key,null,"level","blink",true) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Phase` · L578–578

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:578–578](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L578-L578)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Phase() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 578 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_measurementBlinkVisible") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Keys` · L579–579

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:579–579](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L579-L579)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<string> Keys() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.Generic.HashSet<string> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 579 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(map,"_measurementBlinkKeys") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunExpandedScatterMapChecks` · L626–657

[tests/ManualInspection/UiHarness/CellOverviewCases.cs:626–657](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L626-L657)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunExpandedScatterMapChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/CellOverviewCases.cs:281:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 628 | OverviewSnapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 628 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 629 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 630 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 631 | new Window | unresolved | None |
| 632 | window.Show | unresolved | None |
| 632 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 632 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 632 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 632 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 633 | view.FindName | unresolved | None |
| 633 | view.FindName | unresolved | None |
| 634 | view.FindName | unresolved | None |
| 634 | view.FindName | unresolved | None |
| 638 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 639 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 639 | scroll.ScrollToTop | unresolved | None |
| 639 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 639 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:336 |
| 639 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 640 | Math.Max | candidate | OverloadResolutionFailure |
| 641 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 641 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 642 | Slots(map).Values.All | candidate | OverloadResolutionFailure |
| 642 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 644 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 644 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 644 | Render | candidate | OverloadResolutionFailure |
| 644 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 645 | view.FindName | unresolved | None |
| 645 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 646 | view.FindName | unresolved | None |
| 647 | scatter.TransformToAncestor(chartViewport).TransformBounds | unresolved | None |
| 647 | scatter.TransformToAncestor | unresolved | None |
| 647 | new Rect | unresolved | None |
| 648 | Test | candidate | OverloadResolutionFailure |
| 650 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 650 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 650 | Render | candidate | OverloadResolutionFailure |
| 650 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 651 | view.FindName | unresolved | None |
| 651 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 651 | scroll.ScrollToTop | unresolved | None |
| 651 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 653 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 655 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 656 | window.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OverviewSnapshot() |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 628 | local-declaration | 지역 변수를 선언합니다: var state=OverviewSnapshot(); |
| 628 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 628 | variable-initializer | 변수의 초기값을 지정합니다: state=OverviewSnapshot() |
| 628 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 629 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 629 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>false |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false} |
| 629 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false}; |
| 629 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false} |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 631 | assignment | 값을 대상에 대입합니다: Width=1120 |
| 631 | assignment | 값을 대상에 대입합니다: Height=560 |
| 631 | assignment | 값을 대상에 대입합니다: Content=view |
| 631 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 631 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 631 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 631 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 631 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 631 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 631 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 631 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",0) |
| 632 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 633 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 633 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 633 | local-declaration | 지역 변수를 선언합니다: var scatter=(CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 633 | variable-initializer | 변수의 초기값을 지정합니다: scatter=(CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 634 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 634 | local-declaration | 지역 변수를 선언합니다: var section=(Expander)view.FindName("ScatterSection"); |
| 634 | local-declaration | 지역 변수를 선언합니다: var scroll=(ScrollViewer)view.FindName("WorkspaceScroll"); |
| 634 | variable-initializer | 변수의 초기값을 지정합니다: section=(Expander)view.FindName("ScatterSection") |
| 634 | variable-initializer | 변수의 초기값을 지정합니다: scroll=(ScrollViewer)view.FindName("WorkspaceScroll") |
| 635 | local-declaration | 지역 변수를 선언합니다: var collapsedRestored=true; |
| 635 | variable-initializer | 변수의 초기값을 지정합니다: collapsedRestored=true |
| 636 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[]{(Width:1120d,Height:560d,Name:"compact"),(Width:1480d,Height:900d,Name:"wide")}) |
| 638 | assignment | 값을 대상에 대입합니다: window.Width=size.Width |
| 638 | assignment | 값을 대상에 대입합니다: window.Height=size.Height |
| 638 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 639 | assignment | 값을 대상에 대입합니다: section.IsExpanded=true |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scroll.ScrollToTop() |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 639 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 640 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(240,scroll.ViewportHeight*.45) |
| 640 | local-declaration | 지역 변수를 선언합니다: var minimum=Math.Max(240,scroll.ViewportHeight*.45); |
| 640 | variable-initializer | 변수의 초기값을 지정합니다: minimum=Math.Max(240,scroll.ViewportHeight*.45) |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("expanded_scatter_preserves_usable_map_height_"+size.Name,map.ActualHeight+.5>=minimum&&Slots(map).Count==state.Points.Count &&Slots(map).Values.All(r=>r.Left>=-.1&&r.Top>=-.1&&r.Right<=map.ActualWidth+.1&&r.Bottom<… |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).Values.All(r=>r.Left>=-.1&&r.Top>=-.1&&r.Right<=map.ActualWidth+.1&&r.Bottom<=map.ActualHeight+.1) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"expanded-map-"+theme.ToLowerInvariant()+"-"+size.Name+".png") |
| 644 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 644 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 645 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("ScatterPaneTabs")).SelectedIndex=0 |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPaneTabs") |
| 645 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 646 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSectionContent") |
| 646 | local-declaration | 지역 변수를 선언합니다: var chartViewport=(ScrollViewer)view.FindName("ScatterSectionContent"); |
| 646 | variable-initializer | 변수의 초기값을 지정합니다: chartViewport=(ScrollViewer)view.FindName("ScatterSectionContent") |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.TransformToAncestor(chartViewport).TransformBounds(new Rect(scatter.RenderSize)) |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scatter.TransformToAncestor(chartViewport) |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(scatter.RenderSize) |
| 647 | local-declaration | 지역 변수를 선언합니다: var bounds=scatter.TransformToAncestor(chartViewport).TransformBounds(new Rect(scatter.RenderSize)); |
| 647 | variable-initializer | 변수의 초기값을 지정합니다: bounds=scatter.TransformToAncestor(chartViewport).TransformBounds(new Rect(scatter.RenderSize)) |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("left_scatter_plot_remains_reachable_without_central_scroll_"+size.Name,scatter.IsVisible&&bounds.Top>=-1&&bounds.Bottom<=chartViewport.ViewportHeight+1 &&scroll.ScrollableHeight<=1&&scatter.Metrics.Count>0&&fake.Ca… |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"expanded-scatter-plot-"+theme.ToLowerInvariant()+"-"+size.Name+".png") |
| 650 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 650 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 651 | assignment | 값을 대상에 대입합니다: section.IsExpanded=false |
| 651 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("LeftInspectorSection")).IsExpanded=false |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scroll.ScrollToTop() |
| 651 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 652 | assignment | 값을 대상에 대입합니다: collapsedRestored&=scroll.ScrollableHeight<=1&&scroll.ScrollableWidth<=1&&map.ActualHeight>=view.ActualHeight*.64 |
| 653 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="expanded-map-access",size.Name,mapMinExpanded=minimum,collapsedMapHeight=map.ActualHeight,scroll.ScrollableHeight}) |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("closing_scatter_restores_map_first_no_scroll_at_both_sizes",collapsedRestored&&fake.Calls.Count==0) |
| 656 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunExpandedScatterMapChecks"]
 N0["L636 foreach"]
 M -->|포함| N0
 N1["L644 foreach"]
 N0 -->|포함| N1
 N2["L650 foreach"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/CellOverviewCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
