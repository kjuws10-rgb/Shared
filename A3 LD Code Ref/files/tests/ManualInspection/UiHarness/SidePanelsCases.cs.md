# tests/ManualInspection/UiHarness/SidePanelsCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 7ee454661d0a5fd8db65ae8b34cb2b38f0dd5ffa7ecb1e31c9d2932a32e0cf66 |
| 파일 분류 | code |
| 원본 크기/행 | 18,102 bytes / 159 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/400b5137762c9fc74b3e.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–159 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| SidePanels | MethodDeclaration | L12–27 | int Program.SidePanels() |
| RunSidePanelLayoutChecks | MethodDeclaration | L29–120 | void Program.RunSidePanelLayoutChecks(System.Collections.Generic.List<object>) |
| Named | LocalFunctionStatement | L38–38 | T Named<T>(string) |
| Choose | LocalFunctionStatement | L39–39 | void Choose(string, int) |
| OpenBoth | LocalFunctionStatement | L40–40 | void OpenBoth() |
| Fits | LocalFunctionStatement | L41–47 | bool Fits(string, string) |
| NoOuterScroll | LocalFunctionStatement | L48–48 | bool NoOuterScroll() |
| RunSidePanelFirstLoadChecks | MethodDeclaration | L122–148 | void Program.RunSidePanelFirstLoadChecks() |
| RunSidePanelSourceChecks | MethodDeclaration | L150–158 | void Program.RunSidePanelSourceChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `SidePanels` · L12–27

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:12–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L12-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.SidePanels() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 17 | RunSidePanelLayoutChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | RunSidePanelFirstLoadChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | RunSidePanelSourceChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 23 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 23 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 23 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 23 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 23 | File.ReadAllBytes | unresolved | None |
| 23 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 24 | File.WriteAllText | unresolved | None |
| 24 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 24 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 25 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 26 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 14 | local-declaration | 지역 변수를 선언합니다: var observations=new List<object>(); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: observations=new List<object>() |
| 15 | try | 예외 처리 범위입니다: try |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSidePanelLayoutChecks(observations) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSidePanelFirstLoadChecks() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSidePanelSourceChecks() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_unexpected_exception",false,error.ToString()) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 21 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 22 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs"}; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs"} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file))) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,file)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,file) |
| 23 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-side-panels-results.json") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-side-panels-results.json"),JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Real sou… |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Real source-linked WPF View and actual theme resources with synthetic immutabl… |
| 25 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Side panels UI: {Checks.Count-_failures}/{Checks.Count}") |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SidePanels"]
 N0["L15 try"]
 M -->|포함| N0
 N1["L21 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSidePanelLayoutChecks` · L29–120

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:29–120](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L29-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunSidePanelLayoutChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="R"+i,CreatedAt="11-24 12:00",Reason="합성 검증 적용 이력"}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiRevision[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.ToArray<Drilling.UI.Views.CManualInspectionUiRevision>() |
| 32 | Enumerable.Range(1,8).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionUiRevision>(System.Func<int, Drilling.UI.Views.CManualInspectionUiRevision>) |
| 32 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 32 | new CManualInspectionUiRevision | resolved | Drilling.UI.Views.CManualInspectionUiRevision.CManualInspectionUiRevision() · Drilling.UI/Views/CManualInspectionUiContract.cs:145 |
| 33 | new | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow.CManualInspectionUiCandidateRow() · Drilling.UI/Views/CManualInspectionUiContract.cs:129 |
| 34 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 34 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 35 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 36 | new Window | unresolved | None |
| 37 | host.Show | unresolved | None |
| 37 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Test | candidate | OverloadResolutionFailure |
| 49 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | OpenBoth | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Named<CManualInspectionMapControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | new[]{"CellFilter","MeasurementLevelLabel","JudgeFilter","HeadFilter","SourceFilter","SearchBox","SortFilter"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 57 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Named<ComboBox> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Named<TextBox> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Descendants(Named<ScrollViewer>("LeftInspectorScroll")).OfType<Button>().Single | resolved | Button System.Collections.Generic.IEnumerable<Button>.Single<Button>(System.Func<Button, bool>) |
| 59 | Descendants(Named<ScrollViewer>("LeftInspectorScroll")).OfType<Button> | resolved | System.Collections.Generic.IEnumerable<Button> System.Collections.IEnumerable.OfType<Button>() |
| 59 | Descendants | candidate | OverloadResolutionFailure |
| 59 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Equals | candidate | OverloadResolutionFailure |
| 60 | filterReset.TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds | unresolved | None |
| 60 | filterReset.TransformToAncestor | unresolved | None |
| 60 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | new Rect | unresolved | None |
| 61 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 61 | Named<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | filterReset.RaiseEvent | unresolved | None |
| 63 | new RoutedEventArgs | unresolved | None |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Named<CManualInspectionScatterControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Test | candidate | OverloadResolutionFailure |
| 68 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Named<CManualInspectionScatterControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | new[]{"ScatterRangeInput","ScatterRangeApplyButton","ScatterZoomInButton","ScatterZoomOutButton","ScatterAxisText"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 69 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Test | candidate | OverloadResolutionFailure |
| 70 | Named<StackPanel> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | new[]{"DeltaLimitInput","TotalLimitInput","FieldLimitInput","SaveLimitsButton"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 72 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Named<StackPanel> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Descendants(levelPanel).OfType<Button>().LastOrDefault | resolved | Button? System.Collections.Generic.IEnumerable<Button>.LastOrDefault<Button>() |
| 74 | Descendants(levelPanel).OfType<Button> | resolved | System.Collections.Generic.IEnumerable<Button> System.Collections.IEnumerable.OfType<Button>() |
| 74 | Descendants | candidate | OverloadResolutionFailure |
| 75 | .TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds | unresolved | None |
| 75 | .TransformToAncestor | unresolved | None |
| 75 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | new Rect | unresolved | None |
| 76 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Descendants(levelPanel).OfType<TextBox>().Count | resolved | int System.Collections.Generic.IEnumerable<TextBox>.Count<TextBox>() |
| 77 | Descendants(levelPanel).OfType<TextBox> | resolved | System.Collections.Generic.IEnumerable<TextBox> System.Collections.IEnumerable.OfType<TextBox>() |
| 77 | Descendants | candidate | OverloadResolutionFailure |
| 78 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Test | candidate | OverloadResolutionFailure |
| 79 | Named<ItemsControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Named<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | new[]{"SetReferenceButton","CopyReasonInput","CopyReferenceButton","ClearReferenceButton","PointSummaryPanel"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 80 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | new[]{"BulkApplyButton","OffsetInitButton","RollbackButton","RedoOffsetsButton","PointSummaryPanel"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 82 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | new[]{"OffsetInitButton"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 83 | Fits | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | view.FindName | unresolved | None |
| 84 | view.FindName | unresolved | None |
| 84 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Test | candidate | OverloadResolutionFailure |
| 86 | Named<DataGrid> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | RenderAtScale | candidate | OverloadResolutionFailure |
| 88 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 89 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 91 | OpenBoth | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 92 | Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="LONG-R"+i,CreatedAt="11-24 12:00",Reason=string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12))}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiRevision[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision>.ToArray<Drilling.UI.Views.CManualInspectionUiRevision>() |
| 92 | Enumerable.Range(1,8).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiRevision> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionUiRevision>(System.Func<int, Drilling.UI.Views.CManualInspectionUiRevision>) |
| 92 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 92 | new CManualInspectionUiRevision | resolved | Drilling.UI.Views.CManualInspectionUiRevision.CManualInspectionUiRevision() · Drilling.UI/Views/CManualInspectionUiContract.cs:145 |
| 92 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 92 | Enumerable.Repeat | resolved | System.Collections.Generic.IEnumerable<string> System.Linq.Enumerable.Repeat<string>(string, int) |
| 93 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | history.ScrollToBottom | unresolved | None |
| 93 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | Named<ItemsControl>("RevisionItems").ItemContainerGenerator.ContainerFromIndex | unresolved | None |
| 94 | Named<ItemsControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | .TransformToAncestor(history).TransformBounds | unresolved | None |
| 95 | .TransformToAncestor | unresolved | None |
| 95 | new Rect | unresolved | None |
| 96 | Descendants(lastRevision).OfType<TextBlock>().FirstOrDefault | resolved | TextBlock? System.Collections.Generic.IEnumerable<TextBlock>.FirstOrDefault<TextBlock>() |
| 96 | Descendants(lastRevision).OfType<TextBlock> | resolved | System.Collections.Generic.IEnumerable<TextBlock> System.Collections.IEnumerable.OfType<TextBlock>() |
| 96 | Descendants | candidate | OverloadResolutionFailure |
| 97 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | NoOuterScroll | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Equals | candidate | OverloadResolutionFailure |
| 100 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 100 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Render | candidate | OverloadResolutionFailure |
| 101 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Render | candidate | OverloadResolutionFailure |
| 102 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Test | candidate | OverloadResolutionFailure |
| 103 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Test | candidate | OverloadResolutionFailure |
| 115 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 119 | host.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 32 | assignment | 값을 대상에 대입합니다: Revisions=Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="R"+i,CreatedAt="11-24 12:00",Reason="합성 검증 적용 이력"}).ToArray() |
| 32 | assignment | 값을 대상에 대입합니다: Id="R"+i |
| 32 | assignment | 값을 대상에 대입합니다: CreatedAt="11-24 12:00" |
| 32 | assignment | 값을 대상에 대입합니다: Reason="합성 검증 적용 이력" |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(160) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="R"+i,CreatedAt="11-24 12:00",Reason="합성 검증 적용 이력"}).ToArray() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="R"+i,CreatedAt="11-24 12:00",Reason="합성 검증 적용 이력"}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,8) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRevision{Id="R"+i,CreatedAt="11-24 12:00",Reason="합성 검증 적용 이력"} |
| 32 | local-declaration | 지역 변수를 선언합니다: var state=Snapshot(160) with{Revisions=Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="R"+i,CreatedAt="11-24 12:00",Reason="합성 검증 적용 이력"}).ToArray(), CandidateRows=[new(){Key="C1:H2:S2:B11",Source="MEASURED",Ba |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: state=Snapshot(160) with{Revisions=Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="R"+i,CreatedAt="11-24 12:00",Reason="합성 검증 적용 이력"}).ToArray(), CandidateRows=[new(){Key="C1:H2:S2:B11",Source="MEASURED",BaseXU |
| 33 | assignment | 값을 대상에 대입합니다: CandidateRows=[new(){Key="C1:H2:S2:B11",Source="MEASURED",BaseXUm=1,BaseYUm=2,DeltaXUm=.2,DeltaYUm=-.3,FinalXUm=1.2,FinalYUm=1.7}] |
| 33 | assignment | 값을 대상에 대입합니다: Key="C1:H2:S2:B11" |
| 33 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 33 | assignment | 값을 대상에 대입합니다: BaseXUm=1 |
| 33 | assignment | 값을 대상에 대입합니다: BaseYUm=2 |
| 33 | assignment | 값을 대상에 대입합니다: DeltaXUm=.2 |
| 33 | assignment | 값을 대상에 대입합니다: DeltaYUm=-.3 |
| 33 | assignment | 값을 대상에 대입합니다: FinalXUm=1.2 |
| 33 | assignment | 값을 대상에 대입합니다: FinalYUm=1.7 |
| 33 | assignment | 값을 대상에 대입합니다: ValidationPassed=true |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){Key="C1:H2:S2:B11",Source="MEASURED",BaseXUm=1,BaseYUm=2,DeltaXUm=.2,DeltaYUm=-.3,FinalXUm=1.2,FinalYUm=1.7} |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 34 | local-declaration | 지역 변수를 선언합니다: var original=JsonSerializer.Serialize(state.Points); |
| 34 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: original=JsonSerializer.Serialize(state.Points) |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 35 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 35 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>false |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false} |
| 35 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false}; |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>false} |
| 36 | assignment | 값을 대상에 대입합니다: Width=1120 |
| 36 | assignment | 값을 대상에 대입합니다: Height=560 |
| 36 | assignment | 값을 대상에 대입합니다: Content=view |
| 36 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 36 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 36 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 36 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 36 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 36 | local-declaration | 지역 변수를 선언합니다: var host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Show() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_default_folded_handles_keep_bottom_table_folded",!Named<Expander>("LeftInspectorSection").IsExpanded&&!Named<Expander>("InspectorSection").IsExpanded&&!Named<Expander>("ResultsSection").IsExpanded) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("LeftInspectorSection") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("InspectorSection") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("ResultsSection") |
| 50 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[]{(Name:"notebook",W:1120d,H:560d,Scale:1d),(Name:"wide",W:1490d,H:900d,Scale:1d),(Name:"dpi125",W:1400/1.25,H:900/1.25,Scale:1.25),(Name:"dpi150",W:1490/1.5,H:900/1.5,Scale:1.5)}) |
| 52 | assignment | 값을 대상에 대입합니다: host.Width=size.W |
| 52 | assignment | 값을 대상에 대입합니다: host.Height=size.H |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenBoth() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",0) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("RightPaneTabs",0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<CManualInspectionMapControl>("PositionMap") |
| 54 | local-declaration | 지역 변수를 선언합니다: var map=Named<CManualInspectionMapControl>("PositionMap"); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: map=Named<CManualInspectionMapControl>("PositionMap") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_both_open_keep_central_map_readable_"+size.Name,map.ActualWidth>=350&&map.ActualHeight>=250&&NoOuterScroll()) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_common_point_summary_stays_visible_"+size.Name,Fits("PointSummaryPanel","InspectorScroll")&&Fits("PointTitleText","InspectorScroll")&&Fits("MeasureCurrentButton","InspectorScroll")) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("PointSummaryPanel","InspectorScroll") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("PointTitleText","InspectorScroll") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("MeasureCurrentButton","InspectorScroll") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_filter_controls_fit_without_outer_scroll_"+size.Name,new[]{"CellFilter","MeasurementLevelLabel","JudgeFilter","HeadFilter","SourceFilter","SearchBox","SortFilter"}.All(name=>Fits(name,"LeftInspectorScro… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"CellFilter","MeasurementLevelLabel","JudgeFilter","HeadFilter","SourceFilter","SearchBox","SortFilter"}.All(name=>Fits(name,"LeftInspectorScroll")) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits(name,"LeftInspectorScroll") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 58 | assignment | 값을 대상에 대입합니다: Named<ComboBox>("JudgeFilter").SelectedIndex=3 |
| 58 | assignment | 값을 대상에 대입합니다: Named<TextBox>("SearchBox").Text="C1" |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ComboBox>("JudgeFilter") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TextBox>("SearchBox") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(Named<ScrollViewer>("LeftInspectorScroll")).OfType<Button>().Single(button=>Equals(button.Content,"필터 초기화")) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(Named<ScrollViewer>("LeftInspectorScroll")).OfType<Button>() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(Named<ScrollViewer>("LeftInspectorScroll")) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>("LeftInspectorScroll") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(button.Content,"필터 초기화") |
| 59 | local-declaration | 지역 변수를 선언합니다: var filterReset=Descendants(Named<ScrollViewer>("LeftInspectorScroll")).OfType<Button>().Single(button=>Equals(button.Content,"필터 초기화")); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: filterReset=Descendants(Named<ScrollViewer>("LeftInspectorScroll")).OfType<Button>().Single(button=>Equals(button.Content,"필터 초기화")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: filterReset.TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds(new Rect(filterReset.RenderSize)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: filterReset.TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>("LeftInspectorScroll") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(filterReset.RenderSize) |
| 60 | local-declaration | 지역 변수를 선언합니다: var resetBounds=filterReset.TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds(new Rect(filterReset.RenderSize)); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: resetBounds=filterReset.TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds(new Rect(filterReset.RenderSize)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Named<TextBlock>("FilterNoticeText").Text) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TextBlock>("FilterNoticeText") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_active_filter_notice_keeps_reset_and_fields_reachable_"+size.Name,!string.IsNullOrWhiteSpace(Named<TextBlock>("FilterNoticeText").Text) &&Fits("SortFilter","LeftInspectorScroll")&&resetBounds.Bottom<=Na… |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("SortFilter","LeftInspectorScroll") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>("LeftInspectorScroll") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: filterReset.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",1) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_legend_is_on_left_"+size.Name,Fits("MapLegendItems","LeftInspectorScroll")) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("MapLegendItems","LeftInspectorScroll") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",2) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_work_info_is_on_left_"+size.Name,Fits("StagePositionText","LeftInspectorScroll")&&Fits("PersistenceText","LeftInspectorScroll")) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("StagePositionText","LeftInspectorScroll") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("PersistenceText","LeftInspectorScroll") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",3) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("ScatterPaneTabs",0) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_scatter_graph_is_full_left_page_without_moving_map_"+size.Name,Fits("ScatterPlot","LeftInspectorScroll")&&Named<CManualInspectionScatterControl>("ScatterPlot").ActualWidth>=180&&NoOuterScroll()) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("ScatterPlot","LeftInspectorScroll") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<CManualInspectionScatterControl>("ScatterPlot") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("ScatterPaneTabs",1) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_scatter_statistics_is_separate_page_"+size.Name,Named<ScrollViewer>("ScatterStatisticsScroll").IsVisible&&!Named<CManualInspectionScatterControl>("ScatterPlot").IsVisible) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>("ScatterStatisticsScroll") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<CManualInspectionScatterControl>("ScatterPlot") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("ScatterPaneTabs",2) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_scatter_axis_controls_remain_reachable_"+size.Name,new[]{"ScatterRangeInput","ScatterRangeApplyButton","ScatterZoomInButton","ScatterZoomOutButton","ScatterAxisText"}.All(name=>Fits(name,"LeftInspectorS… |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"ScatterRangeInput","ScatterRangeApplyButton","ScatterZoomInButton","ScatterZoomOutButton","ScatterAxisText"}.All(name=>Fits(name,"LeftInspectorScroll")) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits(name,"LeftInspectorScroll") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("ScatterPaneTabs",3) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_scatter_scope_is_separate_page_"+size.Name,Named<StackPanel>("ScatterScopeControls").IsVisible&&NoOuterScroll()) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<StackPanel>("ScatterScopeControls") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",4) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("SettingsPaneTabs",0) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_measurement_settings_fit_"+size.Name,Fits("MeasurementModeCombo","LeftInspectorScroll")&&Fits("LevelsButton","LeftInspectorScroll")) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("MeasurementModeCombo","LeftInspectorScroll") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("LevelsButton","LeftInspectorScroll") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("SettingsPaneTabs",1) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_all_limit_settings_fit_"+size.Name,new[]{"DeltaLimitInput","TotalLimitInput","FieldLimitInput","SaveLimitsButton"}.All(name=>Fits(name,"LeftInspectorScroll"))) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"DeltaLimitInput","TotalLimitInput","FieldLimitInput","SaveLimitsButton"}.All(name=>Fits(name,"LeftInspectorScroll")) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits(name,"LeftInspectorScroll") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("SettingsPaneTabs",2) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<StackPanel>("LevelSettingsPanel") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(levelPanel).OfType<Button>().LastOrDefault() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(levelPanel).OfType<Button>() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(levelPanel) |
| 74 | local-declaration | 지역 변수를 선언합니다: var levelPanel=Named<StackPanel>("LevelSettingsPanel"); |
| 74 | local-declaration | 지역 변수를 선언합니다: var levelSave=Descendants(levelPanel).OfType<Button>().LastOrDefault(); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: levelPanel=Named<StackPanel>("LevelSettingsPanel") |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: levelSave=Descendants(levelPanel).OfType<Button>().LastOrDefault() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds(new Rect(levelSave.RenderSize)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>("LeftInspectorScroll") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(levelSave.RenderSize) |
| 75 | local-declaration | 지역 변수를 선언합니다: var levelSaveBounds=levelSave?.TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds(new Rect(levelSave.RenderSize)); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: levelSaveBounds=levelSave?.TransformToAncestor(Named<ScrollViewer>("LeftInspectorScroll")).TransformBounds(new Rect(levelSave.RenderSize)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_level_settings_build_compact_reachable_page_"+size.Name,levelPanel.Children.Count>0&&Fits("LevelSettingsPanel","LeftInspectorScroll")&&NoOuterScroll()) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits("LevelSettingsPanel","LeftInspectorScroll") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(levelPanel).OfType<TextBox>().Count() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(levelPanel).OfType<TextBox>() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(levelPanel) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_real_level_editor_last_apply_button_fits_"+size.Name,Descendants(levelPanel).OfType<TextBox>().Count()==7&&levelSave is{IsVisible:true} &&levelSaveBounds is{} box&&box.Top>=-1&&box.Bottom<=Named<ScrollV… |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>("LeftInspectorScroll") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",5) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_revision_history_is_on_left_"+size.Name,Named<ItemsControl>("RevisionItems").IsVisible&&Named<TextBlock>("OffsetHistoryText").IsVisible) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ItemsControl>("RevisionItems") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TextBlock>("OffsetHistoryText") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("RightPaneTabs",1) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_reference_copy_controls_fit_and_summary_remains_"+size.Name,new[]{"SetReferenceButton","CopyReasonInput","CopyReferenceButton","ClearReferenceButton","PointSummaryPanel"}.All(name=>Fits(name,"InspectorS… |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"SetReferenceButton","CopyReasonInput","CopyReferenceButton","ClearReferenceButton","PointSummaryPanel"}.All(name=>Fits(name,"InspectorScroll")) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits(name,"InspectorScroll") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("RightPaneTabs",2) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_correction_actions_fit_right_page_"+size.Name,new[]{"BulkApplyButton","OffsetInitButton","RollbackButton","RedoOffsetsButton","PointSummaryPanel"}.All(name=>Fits(name,"InspectorScroll"))&&NoOuterScroll(… |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"BulkApplyButton","OffsetInitButton","RollbackButton","RedoOffsetsButton","PointSummaryPanel"}.All(name=>Fits(name,"InspectorScroll")) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits(name,"InspectorScroll") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_offset_init_controls_fit_right_page_"+size.Name,new[]{"OffsetInitButton"}.All(name=>Fits(name,"InspectorScroll"))&&NoOuterScroll()) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"OffsetInitButton"}.All(name=>Fits(name,"InspectorScroll")) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fits(name,"InspectorScroll") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_candidate_page_preserves_grid_and_validation_controls_"+size.Name,view.FindName("CandidateGrid") is null&&view.FindName("ValidationText") is null&&NoOuterScroll()) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CandidateGrid") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ValidationText") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 85 | assignment | 값을 대상에 대입합니다: Named<Expander>("ResultsSection").IsExpanded=true |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("ResultsSection") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_bottom_table_expansion_never_scrolls_entire_workspace_"+size.Name,Named<DataGrid>("ResultGrid").IsVisible&&NoOuterScroll()&&map.ActualWidth>=350&&map.ActualHeight>=150) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<DataGrid>("ResultGrid") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 87 | assignment | 값을 대상에 대입합니다: Named<Expander>("ResultsSection").IsExpanded=false |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("ResultsSection") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",0) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("RightPaneTabs",1) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RenderAtScale(view,"side-panels-"+size.Name+"-"+theme.ToLowerInvariant()+".png",size.Scale) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 88 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{kind="side-layout",name=size.Name,widthDip=size.W,heightDip=size.H,mapWidthDip=map.ActualWidth,mapHeightDip=map.ActualHeight,outerScroll=false,dpiIsEquivalentSpaceAndRenderOnly=true}) |
| 91 | assignment | 값을 대상에 대입합니다: host.Width=1120 |
| 91 | assignment | 값을 대상에 대입합니다: host.Height=560 |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OpenBoth() |
| 92 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 92 | assignment | 값을 대상에 대입합니다: Revisions=Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="LONG-R"+i,CreatedAt="11-24 12:00",Reason=string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12))}).ToArray() |
| 92 | assignment | 값을 대상에 대입합니다: Id="LONG-R"+i |
| 92 | assignment | 값을 대상에 대입합니다: CreatedAt="11-24 12:00" |
| 92 | assignment | 값을 대상에 대입합니다: Reason=string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=state.Version+1,Revisions=Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="LONG-R"+i,CreatedAt="11-24 12:00",Reason=string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근… |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="LONG-R"+i,CreatedAt="11-24 12:00",Reason=string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12))}).ToArray() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,8).Select(i=>new CManualInspectionUiRevision{Id="LONG-R"+i,CreatedAt="11-24 12:00",Reason=string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12))}) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,8) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRevision{Id="LONG-R"+i,CreatedAt="11-24 12:00",Reason=string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12))} |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" · ",Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Repeat("합성 긴 적용 이력과 보정 근거",12) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",5) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>("HistoryItemsScroll") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: history.ScrollToBottom() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 93 | local-declaration | 지역 변수를 선언합니다: var history=Named<ScrollViewer>("HistoryItemsScroll"); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: history=Named<ScrollViewer>("HistoryItemsScroll") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ItemsControl>("RevisionItems").ItemContainerGenerator.ContainerFromIndex(7) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ItemsControl>("RevisionItems") |
| 94 | local-declaration | 지역 변수를 선언합니다: var lastRevision=Named<ItemsControl>("RevisionItems").ItemContainerGenerator.ContainerFromIndex(7) as FrameworkElement; |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: lastRevision=Named<ItemsControl>("RevisionItems").ItemContainerGenerator.ContainerFromIndex(7) as FrameworkElement |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TransformToAncestor(history).TransformBounds(new Rect(lastRevision.RenderSize)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .TransformToAncestor(history) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(lastRevision.RenderSize) |
| 95 | local-declaration | 지역 변수를 선언합니다: var lastBounds=lastRevision?.TransformToAncestor(history).TransformBounds(new Rect(lastRevision.RenderSize)); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: lastBounds=lastRevision?.TransformToAncestor(history).TransformBounds(new Rect(lastRevision.RenderSize)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(lastRevision).OfType<TextBlock>().FirstOrDefault() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(lastRevision).OfType<TextBlock>() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Descendants(lastRevision) |
| 96 | conditional-expression | 조건에 따라 결과식을 선택합니다: lastRevision is null?null:Descendants(lastRevision).OfType<TextBlock>().FirstOrDefault() |
| 96 | local-declaration | 지역 변수를 선언합니다: var lastRevisionText=lastRevision is null?null:Descendants(lastRevision).OfType<TextBlock>().FirstOrDefault(); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: lastRevisionText=lastRevision is null?null:Descendants(lastRevision).OfType<TextBlock>().FirstOrDefault() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NoOuterScroll() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_long_eight_revision_rows_fit_without_scroll_and_keep_full_tooltip",history.ScrollableHeight<=1&&history.ViewportHeight>0&&NoOuterScroll() &&lastBounds is{} last&&last.Bottom<=history.ActualHeight+1&&las… |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(lastRevisionText.ToolTip,lastRevisionText.Text) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",3) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("ScatterPaneTabs",0) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("RightPaneTabs",2) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"side-panels-map-scatter-correction-dark.png") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",4) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("SettingsPaneTabs",2) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"side-panels-level-settings-dark.png") |
| 102 | assignment | 값을 대상에 대입합니다: Named<Expander>("SearchSection").IsExpanded=false |
| 102 | assignment | 값을 대상에 대입합니다: Named<Expander>("SearchSection").IsExpanded=true |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",3) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("SearchSection") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("SearchSection") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_legacy_search_expansion_opens_left_filter_page",Named<Expander>("LeftInspectorSection").IsExpanded&&Named<TabControl>("LeftPaneTabs").SelectedIndex==0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("LeftInspectorSection") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("LeftPaneTabs") |
| 104 | assignment | 값을 대상에 대입합니다: Named<Expander>("ScatterSettingsSection").IsExpanded=false |
| 104 | assignment | 값을 대상에 대입합니다: Named<Expander>("ScatterSettingsSection").IsExpanded=true |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("ScatterSettingsSection") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("ScatterSettingsSection") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_legacy_scatter_settings_expansion_opens_left_axis_page",Named<TabControl>("LeftPaneTabs").SelectedIndex==3&&Named<TabControl>("ScatterPaneTabs").SelectedIndex==2) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("LeftPaneTabs") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("ScatterPaneTabs") |
| 106 | assignment | 값을 대상에 대입합니다: Named<Expander>("ReferenceSection").IsExpanded=false |
| 106 | assignment | 값을 대상에 대입합니다: Named<Expander>("ReferenceSection").IsExpanded=true |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("ReferenceSection") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("ReferenceSection") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_legacy_reference_expansion_opens_right_reference_page",Named<TabControl>("RightPaneTabs").SelectedIndex==1) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("RightPaneTabs") |
| 108 | assignment | 값을 대상에 대입합니다: Named<Expander>("CorrectionSection").IsExpanded=false |
| 108 | assignment | 값을 대상에 대입합니다: Named<Expander>("CorrectionSection").IsExpanded=true |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("CorrectionSection") |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("CorrectionSection") |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_legacy_correction_expansion_opens_right_correction_page",Named<TabControl>("RightPaneTabs").SelectedIndex==2) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("RightPaneTabs") |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("SettingsPaneTabs",2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",3) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("ScatterPaneTabs",2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("RightPaneTabs",2) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"CaptureWorkspaceView") |
| 111 | local-declaration | 지역 변수를 선언합니다: var bookmark=Invoke(view,"CaptureWorkspaceView")!; |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: bookmark=Invoke(view,"CaptureWorkspaceView")! |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("ScatterPaneTabs",0) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("SettingsPaneTabs",0) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("LeftPaneTabs",0) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose("RightPaneTabs",1) |
| 113 | assignment | 값을 대상에 대입합니다: Named<Expander>("LeftInspectorSection").IsExpanded=false |
| 113 | assignment | 값을 대상에 대입합니다: Named<Expander>("InspectorSection").IsExpanded=false |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("LeftInspectorSection") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("InspectorSection") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"RestoreWorkspaceView",bookmark) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("LeftInspectorSection") |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("InspectorSection") |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_file_return_restores_both_panes_and_active_pages",Named<Expander>("LeftInspectorSection").IsExpanded&&Named<Expander>("InspectorSection").IsExpanded &&Named<TabControl>("LeftPaneTabs").SelectedIndex==3&… |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("LeftPaneTabs") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("RightPaneTabs") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("ScatterPaneTabs") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>("SettingsPaneTabs") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_navigation_and_layout_never_mutate_measurements_or_dispatch_equipment",fake.Calls.Count==0&&JsonSerializer.Serialize(state.Points)==original) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSidePanelLayoutChecks"]
 N0["L50 foreach"]
 M -->|포함| N0
 N1["L88 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Named` · L38–38

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | T Named<T>(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | T |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | view.FindName | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Choose` · L39–39

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Choose(string, int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| index | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 39 | Named<TabControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | assignment | 값을 대상에 대입합니다: Named<TabControl>(name).SelectedIndex=index |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<TabControl>(name) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `OpenBoth` · L40–40

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void OpenBoth() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Named<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | assignment | 값을 대상에 대입합니다: Named<Expander>("LeftInspectorSection").IsExpanded=true |
| 40 | assignment | 값을 대상에 대입합니다: Named<Expander>("InspectorSection").IsExpanded=true |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("LeftInspectorSection") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<Expander>("InspectorSection") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Fits` · L41–47

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:41–47](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L41-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Fits(string, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| scrollName | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | Named<FrameworkElement> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Named<FrameworkElement> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | element.TransformToAncestor(parent).TransformBounds | unresolved | None |
| 45 | element.TransformToAncestor | unresolved | None |
| 45 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<FrameworkElement>(name) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<FrameworkElement>(scrollName) |
| 43 | local-declaration | 지역 변수를 선언합니다: var element=Named<FrameworkElement>(name); |
| 43 | local-declaration | 지역 변수를 선언합니다: var parent=Named<FrameworkElement>(scrollName); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: element=Named<FrameworkElement>(name) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: parent=Named<FrameworkElement>(scrollName) |
| 44 | if | 조건에 따라 분기합니다: if (!element.IsVisible&#124;&#124;element.ActualHeight<=0&#124;&#124;element.ActualWidth<=0) |
| 44 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.TransformToAncestor(parent).TransformBounds(new Rect(element.RenderSize)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.TransformToAncestor(parent) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(element.RenderSize) |
| 45 | local-declaration | 지역 변수를 선언합니다: var rect=element.TransformToAncestor(parent).TransformBounds(new Rect(element.RenderSize)); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: rect=element.TransformToAncestor(parent).TransformBounds(new Rect(element.RenderSize)) |
| 46 | return | 호출자에게 값 또는 제어를 반환합니다: return rect.Left>=-1&&rect.Top>=-1&&rect.Right<=parent.ActualWidth+1&&rect.Bottom<=parent.ActualHeight+1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Fits"]
 N0["L44 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `NoOuterScroll` · L48–48

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool NoOuterScroll() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 48 | new[]{"WorkspaceScroll","LeftInspectorScroll","InspectorScroll"}.All | candidate | OverloadResolutionFailure |
| 48 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Named<ScrollViewer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"WorkspaceScroll","LeftInspectorScroll","InspectorScroll"}.All(name=>Named<ScrollViewer>(name).ScrollableHeight<=1&&Named<ScrollViewer>(name).ScrollableWidth<=1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>(name) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Named<ScrollViewer>(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSidePanelFirstLoadChecks` · L122–148

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:122–148](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L122-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunSidePanelFirstLoadChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 124 | Snapshot(2).Points.Select(p=>p with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,OriginalJudge="UNMEASURED",OriginalXUm=null,OriginalYUm=null, HasAppliedOffset=false,IsProxy=false,ReferenceKey="",CanUseImportedForCorrection=false,ReferenceFinalXUm=null,ReferenceFinalYUm=null,CanCopyReferenceState=true}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 124 | Snapshot(2).Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 124 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | new CManualInspectionUiSnapshot | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |
| 127 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 128 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 129 | new Window | unresolved | None |
| 129 | host.Show | unresolved | None |
| 129 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | view.FindName | unresolved | None |
| 130 | view.FindName | unresolved | None |
| 130 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 132 | ((Button)view.FindName("SetReferenceButton")).RaiseEvent | unresolved | None |
| 132 | view.FindName | unresolved | None |
| 132 | new RoutedEventArgs | unresolved | None |
| 133 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 133 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Test | candidate | OverloadResolutionFailure |
| 134 | view.FindName | unresolved | None |
| 134 | view.FindName | unresolved | None |
| 135 | ((Button)view.FindName("CopyReferenceButton")).RaiseEvent | unresolved | None |
| 135 | view.FindName | unresolved | None |
| 135 | new RoutedEventArgs | unresolved | None |
| 135 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | ((Button)view.FindName("CopyReferenceButton")).RaiseEvent | unresolved | None |
| 138 | view.FindName | unresolved | None |
| 138 | new RoutedEventArgs | unresolved | None |
| 138 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | view.FindName | unresolved | None |
| 140 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | view.FindName | unresolved | None |
| 141 | Test | candidate | OverloadResolutionFailure |
| 142 | bulk.RaiseEvent | unresolved | None |
| 142 | new RoutedEventArgs | unresolved | None |
| 142 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 143 | view.FindName | unresolved | None |
| 144 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Test | candidate | OverloadResolutionFailure |
| 145 | view.FindName | unresolved | None |
| 146 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | fake.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 147 | host.Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 124 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 124 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 124 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 124 | assignment | 값을 대상에 대입합니다: OriginalJudge="UNMEASURED" |
| 124 | assignment | 값을 대상에 대입합니다: OriginalXUm=null |
| 124 | assignment | 값을 대상에 대입합니다: OriginalYUm=null |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(2) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(2).Points.Select(p=>p with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,OriginalJudge="UNMEASURED",OriginalXUm=null,OriginalYUm=null, HasAppliedOffset=false,IsProxy=false,ReferenceKey="",CanUseImpor… |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(2).Points.Select(p=>p with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,OriginalJudge="UNMEASURED",OriginalXUm=null,OriginalYUm=null, HasAppliedOffset=false,IsProxy=false,ReferenceKey="",CanUseImpor… |
| 124 | local-declaration | 지역 변수를 선언합니다: var points=Snapshot(2).Points.Select(p=>p with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,OriginalJudge="UNMEASURED",OriginalXUm=null,OriginalYUm=null, HasAppliedOffset=false,IsProxy=false,ReferenceKey="",CanUseImpo |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: points=Snapshot(2).Points.Select(p=>p with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,OriginalJudge="UNMEASURED",OriginalXUm=null,OriginalYUm=null, HasAppliedOffset=false,IsProxy=false,ReferenceKey="",CanUseImported |
| 125 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 125 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 125 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 125 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=false |
| 125 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 125 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 125 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=true |
| 126 | assignment | 값을 대상에 대입합니다: Version=9001 |
| 126 | assignment | 값을 대상에 대입합니다: RecipeId="FIRST-LOAD-EMPTY" |
| 126 | assignment | 값을 대상에 대입합니다: RunId="NO-DEVICE" |
| 126 | assignment | 값을 대상에 대입합니다: Points=points |
| 126 | assignment | 값을 대상에 대입합니다: CanBulkApply=false |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiSnapshot{Version=9001,RecipeId="FIRST-LOAD-EMPTY",RunId="NO-DEVICE",Points=points,CanBulkApply=false} |
| 126 | local-declaration | 지역 변수를 선언합니다: var state=new CManualInspectionUiSnapshot{Version=9001,RecipeId="FIRST-LOAD-EMPTY",RunId="NO-DEVICE",Points=points,CanBulkApply=false}; |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: state=new CManualInspectionUiSnapshot{Version=9001,RecipeId="FIRST-LOAD-EMPTY",RunId="NO-DEVICE",Points=points,CanBulkApply=false} |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 127 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 127 | local-declaration | 지역 변수를 선언합니다: var confirmations=0; |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: confirmations=0 |
| 128 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 128 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;} |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;}} |
| 128 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;}}; |
| 128 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return false;}} |
| 129 | assignment | 값을 대상에 대입합니다: Width=1120 |
| 129 | assignment | 값을 대상에 대입합니다: Height=560 |
| 129 | assignment | 값을 대상에 대입합니다: Content=view |
| 129 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 129 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 129 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 129 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 129 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Show() |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 129 | local-declaration | 지역 변수를 선언합니다: var host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: host=new Window{Width=1120,Height=560,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 130 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=true |
| 130 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("RightPaneTabs")).SelectedIndex=1 |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("RightPaneTabs") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([points[0].Key],points[0].Key)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([points[0].Key],points[0].Key) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("SetReferenceButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SetReferenceButton") |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([points[1].Key],points[1].Key)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([points[1].Key],points[1].Key) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_first_empty_model_can_mark_and_copy_reference_state",((Button)view.FindName("SetReferenceButton")).IsEnabled&&((Button)view.FindName("CopyReferenceButton")).IsEnabled) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SetReferenceButton") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("CopyReferenceButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_empty_state_copy_cancel_has_no_backend_action",fake.Calls.Count==0&&confirmations==1) |
| 137 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{confirmations++;return true;} |
| 137 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("CopyReferenceButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_empty_state_copy_accept_requests_only_copy_not_motion_or_apply",fake.Calls.Count==1&&fake.Calls[0].Action==EN_MANUAL_INSPECTION_UI_ACTION.CopyReference&&fake.Calls[0].Request.ReferenceKey==points[0].Key… |
| 140 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("RightPaneTabs")).SelectedIndex=2 |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("RightPaneTabs") |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_first_empty_model_keeps_bulk_explanation_button_enabled",bulk.IsEnabled&&!fake.Snapshot.CanBulkApply) |
| 141 | local-declaration | 지역 변수를 선언합니다: var bulk=(Button)view.FindName("BulkApplyButton"); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: bulk=(Button)view.FindName("BulkApplyButton") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bulk.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 142 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_empty_bulk_explains_without_extra_backend_or_confirmation",fake.Calls.Count==before&&confirmations==2&&!string.IsNullOrWhiteSpace(((TextBlock)view.FindName("MessageText")).Text)) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(((TextBlock)view.FindName("MessageText")).Text) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_first_empty_model_offset_init_is_available",((Button)view.FindName("OffsetInitButton")).IsEnabled) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("OffsetInitButton") |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_initial_empty_values_do_not_become_measured_zero",fake.Snapshot.Points.All(p=>!p.HasWorkingMeasurement&&p.MeasurementXUm is null&&p.MeasurementYUm is null)) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.All(p=>!p.HasWorkingMeasurement&&p.MeasurementXUm is null&&p.MeasurementYUm is null) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSidePanelSourceChecks` · L150–158

[tests/ManualInspection/UiHarness/SidePanelsCases.cs:150–158](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L150-L158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunSidePanelSourceChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/SidePanelsCases.cs:216:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 152 | XDocument.Load | resolved | System.Xml.Linq.XDocument System.Xml.Linq.XDocument.Load(string) |
| 152 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 154 | root.Descendants().Select(element=>(string?)element.Attribute(x+"Name")).Where(name=>name is not null).ToArray | resolved | string?[] System.Collections.Generic.IEnumerable<string?>.ToArray<string?>() |
| 154 | root.Descendants().Select(element=>(string?)element.Attribute(x+"Name")).Where | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<string?>.Where<string?>(System.Func<string?, bool>) |
| 154 | root.Descendants().Select | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement>.Select<System.Xml.Linq.XElement, string?>(System.Func<System.Xml.Linq.XElement, string?>) |
| 154 | root.Descendants | resolved | System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement> System.Xml.Linq.XContainer.Descendants() |
| 154 | element.Attribute | resolved | System.Xml.Linq.XAttribute? System.Xml.Linq.XElement.Attribute(System.Xml.Linq.XName) |
| 156 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | required.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 156 | names.Count | resolved | int System.Collections.Generic.IEnumerable<string?>.Count<string?>(System.Func<string?, bool>) |
| 157 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | root.Descendants().Count | resolved | int System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement>.Count<System.Xml.Linq.XElement>(System.Func<System.Xml.Linq.XElement, bool>) |
| 157 | root.Descendants | resolved | System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement> System.Xml.Linq.XContainer.Descendants() |
| 157 | element.Attribute | resolved | System.Xml.Linq.XAttribute? System.Xml.Linq.XElement.Attribute(System.Xml.Linq.XName) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: XDocument.Load(Path.Combine(_uiSource,"Views","CManualInspectionView.xaml")) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,"Views","CManualInspectionView.xaml") |
| 152 | local-declaration | 지역 변수를 선언합니다: var root=XDocument.Load(Path.Combine(_uiSource,"Views","CManualInspectionView.xaml")); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: root=XDocument.Load(Path.Combine(_uiSource,"Views","CManualInspectionView.xaml")) |
| 153 | local-declaration | 지역 변수를 선언합니다: XNamespace x="http://schemas.microsoft.com/winfx/2006/xaml"; |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: x="http://schemas.microsoft.com/winfx/2006/xaml" |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.Descendants().Select(element=>(string?)element.Attribute(x+"Name")).Where(name=>name is not null).ToArray() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.Descendants().Select(element=>(string?)element.Attribute(x+"Name")).Where(name=>name is not null) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.Descendants().Select(element=>(string?)element.Attribute(x+"Name")) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.Descendants() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.Attribute(x+"Name") |
| 154 | local-declaration | 지역 변수를 선언합니다: var names=root.Descendants().Select(element=>(string?)element.Attribute(x+"Name")).Where(name=>name is not null).ToArray(); |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: names=root.Descendants().Select(element=>(string?)element.Attribute(x+"Name")).Where(name=>name is not null).ToArray() |
| 155 | local-declaration | 지역 변수를 선언합니다: var required=new[]{"LeftInspectorSection","LeftInspectorScroll","LeftPaneTabs","InspectorSection","InspectorScroll","RightPaneTabs","PointSummaryPanel","WorkspaceScroll","PositionMap","ResultGrid","ScatterPlot","ReferenceSection", |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: required=new[]{"LeftInspectorSection","LeftInspectorScroll","LeftPaneTabs","InspectorSection","InspectorScroll","RightPaneTabs","PointSummaryPanel","WorkspaceScroll","PositionMap","ResultGrid","ScatterPlot","ReferenceSection","Cor |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_named_controls_remain_unique_for_real_codebehind",required.All(name=>names.Count(value=>value==name)==1)) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: required.All(name=>names.Count(value=>value==name)==1) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Count(value=>value==name) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("side_panels_all_required_selection_handlers_are_connected",root.Descendants().Count(element=>((string?)element.Attribute("SelectionChanged")) is "LeftPane_SelectionChanged" or "RightPane_SelectionChanged" or "Scatt… |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.Descendants().Count(element=>((string?)element.Attribute("SelectionChanged")) is "LeftPane_SelectionChanged" or "RightPane_SelectionChanged" or "ScatterPane_SelectionChanged" or "SettingsPane_SelectionChanged") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.Descendants() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: element.Attribute("SelectionChanged") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/SidePanelsCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
