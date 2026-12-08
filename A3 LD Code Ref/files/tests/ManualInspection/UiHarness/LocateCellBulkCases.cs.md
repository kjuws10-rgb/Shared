# tests/ManualInspection/UiHarness/LocateCellBulkCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 8acae8351997349edae73b6da5ca6a835bc77b11dc14137eef510b93b70e7ef9 |
| 파일 분류 | code |
| 원본 크기/행 | 17,037 bytes / 165 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/f2869ea1ddc68a6066a8.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–165 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| LocateCellBulk | MethodDeclaration | L12–24 | int Program.LocateCellBulk() |
| RunLocatedPointChecks | MethodDeclaration | L26–84 | void Program.RunLocatedPointChecks() |
| RunOverviewBulkChecks | MethodDeclaration | L86–122 | void Program.RunOverviewBulkChecks() |
| Choose | LocalFunctionStatement | L95–95 | void Choose(params string[]) |
| Save | LocalFunctionStatement | L96–96 | void Save() |
| RunSavedFinalReadoutChecks | MethodDeclaration | L124–164 | void Program.RunSavedFinalReadoutChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `LocateCellBulk` · L12–24

[tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:12–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L12-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.LocateCellBulk() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | RunLocatedPointChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | RunOverviewBulkChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | RunSavedFinalReadoutChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 16 | new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"} .ToDictionary | candidate | OverloadResolutionFailure |
| 17 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,path)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 17 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 17 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 17 | File.ReadAllBytes | unresolved | None |
| 17 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 18 | File.WriteAllText | unresolved | None |
| 18 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 18 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 22 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 23 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunLocatedPointChecks() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunOverviewBulkChecks() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSavedFinalReadoutChecks() |
| 14 | try | 예외 처리 범위입니다: try |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("locate_bulk_unexpected_exception",false,error.ToString()) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 15 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"} .ToDictionary(path=… |
| 16 | local-declaration | 지역 변수를 선언합니다: var hashes=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"} .ToDictionary(path |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: hashes=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"} .ToDictionary(path=>pa |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,path)))).ToLowerInvariant() |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,path)))) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,path))) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,path)) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,path) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-locate-cell-bulk-results.json") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-locate-cell-bulk-results.json"),JsonSerializer.Serialize(new { passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes, scope="Actual source-… |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes, scope="Actual source-linked standalone WPF and current themes with immutable synthetic data and … |
| 22 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Locate/Cell bulk UI: {Checks.Count-_failures}/{Checks.Count}") |
| 23 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LocateCellBulk"]
 N0["L14 try"]
 M -->|포함| N0
 N1["L15 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunLocatedPointChecks` · L26–84

[tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:26–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L26-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunLocatedPointChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 31 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 32 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | view.FindName | unresolved | None |
| 35 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | view.FindName | unresolved | None |
| 36 | view.FindName | unresolved | None |
| 37 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 38 | Test | candidate | OverloadResolutionFailure |
| 38 | view.FindName | unresolved | None |
| 38 | ReferenceEquals | candidate | OverloadResolutionFailure |
| 39 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 41 | locate.RaiseEvent | unresolved | None |
| 41 | new RoutedEventArgs | unresolved | None |
| 41 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 43 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Field<DispatcherTimer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 45 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 46 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | new Rect | unresolved | None |
| 47 | new Point | unresolved | None |
| 47 | new Size | unresolved | None |
| 48 | Test | candidate | OverloadResolutionFailure |
| 48 | rendered.IntersectsWith | unresolved | None |
| 48 | new Rect | unresolved | None |
| 49 | Render | candidate | OverloadResolutionFailure |
| 49 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 50 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | view.FindName | unresolved | None |
| 51 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Test | candidate | OverloadResolutionFailure |
| 53 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Field<DispatcherTimer> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 56 | locate.RaiseEvent | unresolved | None |
| 56 | new RoutedEventArgs | unresolved | None |
| 56 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Field<string>(view,"_localMessage").Contains | resolved | bool string.Contains(string) |
| 57 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 59 | locate.RaiseEvent | unresolved | None |
| 59 | new RoutedEventArgs | unresolved | None |
| 59 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Field<string>(view,"_localMessage").Contains | resolved | bool string.Contains(string) |
| 60 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 61 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | locate.RaiseEvent | unresolved | None |
| 64 | new RoutedEventArgs | unresolved | None |
| 64 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 66 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 68 | locate.RaiseEvent | unresolved | None |
| 68 | new RoutedEventArgs | unresolved | None |
| 68 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 71 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Test | candidate | OverloadResolutionFailure |
| 73 | Invoke | candidate | OverloadResolutionFailure |
| 73 | new RoutedEventArgs | unresolved | None |
| 73 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 77 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | map.LocatePoint | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.LocatePoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1197 |
| 78 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | map.LocatePoint | resolved | bool Drilling.UI.Views.CManualInspectionMapControl.LocatePoint(string) · Drilling.UI/Views/CManualInspectionMapControl.cs:1197 |
| 82 | window.Close | unresolved | None |
| 82 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 30 | assignment | 값을 대상에 대입합니다: CoordinateSignature="LOCATE_FRAME" |
| 30 | assignment | 값을 대상에 대입합니다: StageXmm=0 |
| 30 | assignment | 값을 대상에 대입합니다: StageYmm=0 |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 30 | local-declaration | 지역 변수를 선언합니다: var state=Snapshot(240) with {CoordinateSignature="LOCATE_FRAME",StageXmm=0,StageYmm=0}; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: state=Snapshot(240) with {CoordinateSignature="LOCATE_FRAME",StageXmm=0,StageYmm=0} |
| 31 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 31 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 31 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900) |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?1120:1490 |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?560:900 |
| 32 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900) |
| 33 | try | 예외 처리 범위입니다: try |
| 35 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=true |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LocateCurrentButton") |
| 36 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 36 | local-declaration | 지역 변수를 선언합니다: var locate=(Button)view.FindName("LocateCurrentButton"); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: locate=(Button)view.FindName("LocateCurrentButton") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 37 | local-declaration | 지역 변수를 선언합니다: var point=state.Points[165]; |
| 37 | local-declaration | 지역 변수를 선언합니다: var raw=JsonSerializer.Serialize(state.Points); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: point=state.Points[165] |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: raw=JsonSerializer.Serialize(state.Points) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_button_beside_measure",locate.IsVisible&&view.FindName("MeasureCurrentButton") is Button measure&&ReferenceEquals(locate.Parent,measure.Parent)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MeasureCurrentButton") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(locate.Parent,measure.Parent) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","NG") |
| 40 | assignment | 값을 대상에 대입합니다: fake.OnExecute=(action,request)=>{if(action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)fake.Replace(state with{Version=8,CurrentPositionPointKey=point.Key,StageXmm=12,StageYmm=34});} |
| 40 | assignment | 값을 대상에 대입합니다: Version=8 |
| 40 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 40 | assignment | 값을 대상에 대입합니다: StageXmm=12 |
| 40 | assignment | 값을 대상에 대입합니다: StageYmm=34 |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=8,CurrentPositionPointKey=point.Key,StageXmm=12,StageYmm=34}) |
| 40 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locate.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_fresh_display_only_action",fake.Calls.Count==1&&fake.Calls[0].Action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_opens_exact_cell_focus_and_reveals_filtered_point",Field<int>(view,"_cell")==point.CellNo&&Field<string?>(view,"_focusKey")==point.Key&&Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered… |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_cell") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_focusKey") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered").Any(p=>p.Key==point.Key) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view,"_filtered") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_starts_distinct_500ms_locator",Field<string?>(map,"_locatedPointKey")==point.Key&&Field<bool>(map,"_locationBlinkVisible")&&Field<DispatcherTimer>(map,"_locationBlinkTimer").Interval==TimeSpan.FromM… |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_locatedPointKey") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_locationBlinkVisible") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<DispatcherTimer>(map,"_locationBlinkTimer") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(500) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_leaves_measurements_unchanged",JsonSerializer.Serialize(fake.Snapshot.Points)==raw&&fake.Snapshot.MeasurementSequence==state.MeasurementSequence) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(fake.Snapshot.Points) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 46 | local-declaration | 지역 변수를 선언합니다: var mapped=Slots(map)[point.Key]; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: mapped=Slots(map)[point.Key] |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(new Point(mapped.Left*map.Zoom+map.Pan.X,mapped.Top*map.Zoom+map.Pan.Y),new Size(mapped.Width*map.Zoom,mapped.Height*map.Zoom)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(mapped.Left*map.Zoom+map.Pan.X,mapped.Top*map.Zoom+map.Pan.Y) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Size(mapped.Width*map.Zoom,mapped.Height*map.Zoom) |
| 47 | local-declaration | 지역 변수를 선언합니다: var rendered=new Rect(new Point(mapped.Left*map.Zoom+map.Pan.X,mapped.Top*map.Zoom+map.Pan.Y),new Size(mapped.Width*map.Zoom,mapped.Height*map.Zoom)); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: rendered=new Rect(new Point(mapped.Left*map.Zoom+map.Pan.X,mapped.Top*map.Zoom+map.Pan.Y),new Size(mapped.Width*map.Zoom,mapped.Height*map.Zoom)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_actual_slot_inside_viewport",rendered.IntersectsWith(new Rect(map.RenderSize))) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rendered.IntersectsWith(new Rect(map.RenderSize)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(map.RenderSize) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,$"locate-{theme.ToLowerInvariant()}.png") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_large_map_and_no_workspace_scroll",map.ActualWidth>=350&&((ScrollViewer)view.FindName("WorkspaceScroll")).ScrollableHeight<1) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceLocationBlink") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_blink_toggles_without_equipment",!Field<bool>(map,"_locationBlinkVisible")&&fake.Calls.Count==1) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_locationBlinkVisible") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceLocationBlink") |
| 52 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=0; i<8; i++) |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: i=0 |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_blink_expires_and_stops_timer",Field<string?>(map,"_locatedPointKey") is null&&!Field<DispatcherTimer>(map,"_locationBlinkTimer").IsEnabled) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_locatedPointKey") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<DispatcherTimer>(map,"_locationBlinkTimer") |
| 55 | assignment | 값을 대상에 대입합니다: fake.OnExecute=(action,request)=>{if(action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition)fake.Replace(state with{Version=9,CurrentPositionPointKey=null,LastMeasuredPointKey=point.Key});} |
| 55 | assignment | 값을 대상에 대입합니다: Version=9 |
| 55 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=null |
| 55 | assignment | 값을 대상에 대입합니다: LastMeasuredPointKey=point.Key |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=9,CurrentPositionPointKey=null,LastMeasuredPointKey=point.Key}) |
| 55 | if | 조건에 따라 분기합니다: if (action==EN_MANUAL_INSPECTION_UI_ACTION.LocateCurrentPosition) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locate.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_no_match_never_falls_back_to_recent",Field<string?>(map,"_locatedPointKey") is null&&Field<string>(view,"_localMessage").Contains("일치하는 측정점이 없습니다")) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_locatedPointKey") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_localMessage").Contains("일치하는 측정점이 없습니다") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_localMessage") |
| 58 | assignment | 값을 대상에 대입합니다: fake.OnExecute=(action,request)=>fake.Replace(state with{Version=10,RunId="OTHER_RUN",CurrentPositionPointKey=point.Key}) |
| 58 | assignment | 값을 대상에 대입합니다: Version=10 |
| 58 | assignment | 값을 대상에 대입합니다: RunId="OTHER_RUN" |
| 58 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=10,RunId="OTHER_RUN",CurrentPositionPointKey=point.Key}) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locate.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_frame_change_during_read_blocks_highlight",Field<string?>(map,"_locatedPointKey") is null&&Field<string>(view,"_localMessage").Contains("기준이 바뀌었습니다")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_locatedPointKey") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_localMessage").Contains("기준이 바뀌었습니다") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_localMessage") |
| 61 | assignment | 값을 대상에 대입합니다: Version=20 |
| 61 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=20,CurrentPositionPointKey=point.Key}) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 63 | assignment | 값을 대상에 대입합니다: Version=21 |
| 63 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(fake,"<Snapshot>k__BackingField",state with{Version=21,CurrentPositionPointKey=point.Key}) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locate.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | local-declaration | 지역 변수를 선언합니다: var rejectedCalls=fake.Calls.Count; |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: rejectedCalls=fake.Calls.Count |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_stale_preflight_never_blinks_old_acknowledged_key",fake.Calls.Count==rejectedCalls&&Field<string?>(map,"_locatedPointKey") is null) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_locatedPointKey") |
| 66 | assignment | 값을 대상에 대입합니다: Version=22 |
| 66 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=22,CurrentPositionPointKey=point.Key}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 67 | assignment | 값을 대상에 대입합니다: fake.OnExecute=(_,_)=>throw new IOException("synthetic read failed; old response deliberately retained") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic read failed; old response deliberately retained") |
| 67 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic read failed; old response deliberately retained") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: locate.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_failed_dispatch_never_blinks_old_key",fake.Calls.Count==rejectedCalls+1&&Field<string?>(map,"_locatedPointKey") is null) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_locatedPointKey") |
| 70 | assignment | 값을 대상에 대입합니다: Version=11 |
| 70 | assignment | 값을 대상에 대입합니다: IsBusy=true |
| 70 | assignment | 값을 대상에 대입합니다: IsMeasurementInProgress=true |
| 70 | assignment | 값을 대상에 대입합니다: ActiveMeasurementPointKeys=[point.Key] |
| 70 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 70 | local-declaration | 지역 변수를 선언합니다: var busy=state with{Version=11,IsBusy=true,IsMeasurementInProgress=true,ActiveMeasurementPointKeys=[point.Key],CurrentPositionPointKey=point.Key}; |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: busy=state with{Version=11,IsBusy=true,IsMeasurementInProgress=true,ActiveMeasurementPointKeys=[point.Key],CurrentPositionPointKey=point.Key} |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(busy) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 71 | local-declaration | 지역 변수를 선언합니다: var count=fake.Calls.Count; |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: count=fake.Calls.Count |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_busy_button_disabled",!locate.IsEnabled) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"LocateCurrent_Click",locate,new RoutedEventArgs()) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_busy_cannot_dispatch_second_read",fake.Calls.Count==count) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_measurementBlinkVisible") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"AdvanceLocationBlink") |
| 75 | local-declaration | 지역 변수를 선언합니다: var measured=Field<bool>(map,"_measurementBlinkVisible"); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: measured=Field<bool>(map,"_measurementBlinkVisible") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_independent_locator_never_changes_measurement_blink",Field<bool>(map,"_measurementBlinkVisible")==measured) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(map,"_measurementBlinkVisible") |
| 77 | assignment | 값을 대상에 대입합니다: Version=12 |
| 77 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=12,CurrentPositionPointKey=point.Key}) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.LocatePoint(point.Key) |
| 78 | assignment | 값을 대상에 대입합니다: Version=13 |
| 78 | assignment | 값을 대상에 대입합니다: RunId="NEW_FRAME" |
| 78 | assignment | 값을 대상에 대입합니다: CurrentPositionPointKey=point.Key |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=13,RunId="NEW_FRAME",CurrentPositionPointKey=point.Key}) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_new_frame_clears_old_locator_even_same_key",Field<string?>(map,"_locatedPointKey") is null) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(map,"_locatedPointKey") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"locate_{theme}_unknown_map_key_rejected",!map.LocatePoint("missing")) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.LocatePoint("missing") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 82 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunLocatedPointChecks"]
 N0["L28 foreach"]
 M -->|포함| N0
 N1["L33 try"]
 N0 -->|포함| N1
 N2["L40 if"]
 N1 -->|포함| N2
 N3["L52 for"]
 N1 -->|포함| N3
 N4["L55 if"]
 N1 -->|포함| N4
 N5["L82 finally"]
 N1 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunOverviewBulkChecks` · L86–122

[tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:86–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L86-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunOverviewBulkChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | original.Points.Select(p=>p with{IsMasked=false}).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 88 | original.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 89 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 89 | new Dictionary<int,string> | resolved | System.Collections.Generic.Dictionary<int, string>.Dictionary() |
| 90 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 90 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 90 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | view.FindName | unresolved | None |
| 97 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Test | candidate | OverloadResolutionFailure |
| 99 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | ((TextBlock)view.FindName("SaveStatusText")).Text.Contains | unresolved | None |
| 102 | view.FindName | unresolved | None |
| 102 | ((Expander)view.FindName("CorrectionSection")).Header.ToString()!.Contains | unresolved | None |
| 102 | ((Expander)view.FindName("CorrectionSection")).Header.ToString | unresolved | None |
| 102 | view.FindName | unresolved | None |
| 103 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | fake.Calls[0].Request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 104 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | text.Contains | resolved | bool string.Contains(string) |
| 104 | text.Contains | resolved | bool string.Contains(string) |
| 104 | text.Contains | resolved | bool string.Contains(string) |
| 105 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | bulk.Content.ToString()!.Contains | unresolved | None |
| 105 | bulk.Content.ToString | unresolved | None |
| 105 | ((TextBlock)view.FindName("BulkSummaryText")).Text.Contains | unresolved | None |
| 105 | view.FindName | unresolved | None |
| 106 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | fake.Calls[^1].Request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 110 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | fake.Calls[^1].Request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 112 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 112 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Test | candidate | OverloadResolutionFailure |
| 114 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Test | candidate | OverloadResolutionFailure |
| 115 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | fake.Calls[^1].Request.CellNos.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<int>.SequenceEqual<int>(System.Collections.Generic.IEnumerable<int>) |
| 116 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 116 | new Dictionary<int,int> | resolved | System.Collections.Generic.Dictionary<int, int>.Dictionary() |
| 116 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Choose | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | window.Close | unresolved | None |
| 121 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | assignment | 값을 대상에 대입합니다: IsMasked=false |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: original.Points.Select(p=>p with{IsMasked=false}).ToArray() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: original.Points.Select(p=>p with{IsMasked=false}) |
| 88 | local-declaration | 지역 변수를 선언합니다: var original=Snapshot(240); |
| 88 | local-declaration | 지역 변수를 선언합니다: var points=original.Points.Select(p=>p with{IsMasked=false}).ToArray(); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: original=Snapshot(240) |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: points=original.Points.Select(p=>p with{IsMasked=false}).ToArray() |
| 89 | assignment | 값을 대상에 대입합니다: Version=300 |
| 89 | assignment | 값을 대상에 대입합니다: Points=points |
| 89 | assignment | 값을 대상에 대입합니다: CanBulkApply=true |
| 89 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>{{1,5},{2,3},{3,2}} |
| 89 | assignment | 값을 대상에 대입합니다: CellBulkSummaryTexts=new Dictionary<int,string>{{1,"Cell 1 · 새 OK 5"},{2,"Cell 2 · 새 OK 3"},{3,"Cell 3 · 새 OK 2"}} |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>{{1,5},{2,3},{3,2}} |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,string>{{1,"Cell 1 · 새 OK 5"},{2,"Cell 2 · 새 OK 3"},{3,"Cell 3 · 새 OK 2"}} |
| 89 | local-declaration | 지역 변수를 선언합니다: var state=original with{Version=300,Points=points,CanBulkApply=true,CellBulkEligibleCounts=new Dictionary<int,int>{{1,5},{2,3},{3,2}},CellBulkSummaryTexts=new Dictionary<int,string>{{1,"Cell 1 · 새 OK 5"},{2,"Cell 2 · 새 OK 3"},{3," |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: state=original with{Version=300,Points=points,CanBulkApply=true,CellBulkEligibleCounts=new Dictionary<int,int>{{1,5},{2,3},{3,2}},CellBulkSummaryTexts=new Dictionary<int,string>{{1,"Cell 1 · 새 OK 5"},{2,"Cell 2 · 새 OK 3"},{3,"Cell |
| 90 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 90 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 90 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 90 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view) |
| 91 | try | 예외 처리 범위입니다: try |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 93 | local-declaration | 지역 변수를 선언합니다: var bulk=(Button)view.FindName("BulkApplyButton"); |
| 93 | local-declaration | 지역 변수를 선언합니다: var confirmations=0; |
| 93 | local-declaration | 지역 변수를 선언합니다: string text=""; |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: bulk=(Button)view.FindName("BulkApplyButton") |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: confirmations=0 |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: text="" |
| 94 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,message,_)=>{confirmations++;text=message;return true;} |
| 94 | assignment | 값을 대상에 대입합니다: text=message |
| 94 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",0) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_no_selection_disabled",!bulk.IsEnabled) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.BulkApply,null!) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_empty_never_means_whole_model",fake.Calls.Count==0&&confirmations==0) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[1].Key,points[161].Key) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","NG") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_correction_status_and_section_describe_selected_cells",((TextBlock)view.FindName("SaveStatusText")).Text.Contains("선택 Cell들")&&((Expander)view.FindName("CorrectionSection")).Header.ToString()!.Contain… |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("SaveStatusText")).Text.Contains("선택 Cell들") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SaveStatusText") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Expander)view.FindName("CorrectionSection")).Header.ToString()!.Contains("선택 Cell들") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Expander)view.FindName("CorrectionSection")).Header.ToString() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_uses_only_selected_cell_set_not_focus_or_filter",fake.Calls.Count==1&&fake.Calls[0].Request.CurrentCellNo is null&&fake.Calls[0].Request.CellNos.SequenceEqual([1,3])) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.CellNos.SequenceEqual([1,3]) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_confirmation_lists_cells_and_combined_eligibility",text.Contains("Cell 1, 3")&&text.Contains("새 OK 7")&&text.Contains("다른 Cell은 유지")) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("Cell 1, 3") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("새 OK 7") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("다른 Cell은 유지") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_button_and_summary_describe_explicit_scope",bulk.Content.ToString()!.Contains("선택 2 Cell")&&((TextBlock)view.FindName("BulkSummaryText")).Text.Contains("새 OK 7")) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bulk.Content.ToString()!.Contains("선택 2 Cell") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bulk.Content.ToString() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("BulkSummaryText")).Text.Contains("새 OK 7") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkSummaryText") |
| 106 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{Choose(points[81].Key);return true;} |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[81].Key) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save() |
| 106 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 106 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_selection_cell_change_in_modal_blocks_dispatch",fake.Calls.Count==before) |
| 108 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{Choose(points[3].Key);return true;} |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[1].Key,points[2].Key) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[3].Key) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save() |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_same_cell_point_change_does_not_change_scope",fake.Calls.Count==before+1&&fake.Calls[^1].Request.CellNos.SequenceEqual([1])) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.CellNos.SequenceEqual([1]) |
| 110 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>true |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[1].Key) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("single_cell_bulk_ignores_other_cell_point_selection",fake.Calls[^1].Request.CurrentCellNo==2&&fake.Calls[^1].Request.CellNos.SequenceEqual([2])) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.CellNos.SequenceEqual([2]) |
| 112 | assignment | 값을 대상에 대입합니다: Version=301 |
| 112 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 112 | assignment | 값을 대상에 대입합니다: PendingOffsetCellNo=1 |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=301,IsOffsetEditPending=true,PendingOffsetCellNo=1}) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",0) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[1].Key,points[81].Key) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_pending_cell_cannot_mix_other_cells",!bulk.IsEnabled) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[1].Key) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_pending_exact_single_cell_allowed",bulk.IsEnabled) |
| 115 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save() |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_pending_request_is_explicit_singleton",fake.Calls.Count==before+1&&fake.Calls[^1].Request.CellNos.SequenceEqual([1])) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.CellNos.SequenceEqual([1]) |
| 116 | assignment | 값을 대상에 대입합니다: Version=302 |
| 116 | assignment | 값을 대상에 대입합니다: CellBulkEligibleCounts=new Dictionary<int,int>{{1,5},{2,0},{3,2}} |
| 116 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 116 | assignment | 값을 대상에 대입합니다: confirmations=0 |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=302,CellBulkEligibleCounts=new Dictionary<int,int>{{1,5},{2,0},{3,2}}}) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int,int>{{1,5},{2,0},{3,2}} |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[81].Key) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_zero_eligible_does_not_use_other_cells",fake.Calls.Count==before&&confirmations==0) |
| 118 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>false |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Choose(points[1].Key,points[161].Key) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_bulk_cancel_never_dispatches",fake.Calls.Count==before) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 121 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunOverviewBulkChecks"]
 N0["L91 try"]
 M -->|포함| N0
 N1["L121 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Choose` · L95–95

[tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Choose(params string[]) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:225:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| keys | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 95 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 95 | keys.FirstOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.FirstOrDefault<string>() |
| 95 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs(keys,keys.FirstOrDefault())) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs(keys,keys.FirstOrDefault()) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.FirstOrDefault() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Save` · L96–96

[tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L96-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Save() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 96 | bulk.RaiseEvent | unresolved | None |
| 96 | new RoutedEventArgs | unresolved | None |
| 96 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bulk.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSavedFinalReadoutChecks` · L124–164

[tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:124–164](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L124-L164)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunSavedFinalReadoutChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:225:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary() |
| 136 | new | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 137 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 137 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 138 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 138 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 138 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | view.FindName | unresolved | None |
| 142 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 142 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | view.FindName | unresolved | None |
| 143 | view.FindName | unresolved | None |
| 144 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | measured.Text.Contains | unresolved | None |
| 144 | measured.Text.Contains | unresolved | None |
| 144 | final.Text.Contains | unresolved | None |
| 144 | final.Text.Contains | unresolved | None |
| 144 | final.Text.Contains | unresolved | None |
| 144 | final.Text.Contains | unresolved | None |
| 145 | Test | candidate | OverloadResolutionFailure |
| 146 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 146 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,target,"level",state)).Color.ToString | unresolved | None |
| 146 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 147 | Render | candidate | OverloadResolutionFailure |
| 147 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 148 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 148 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary() |
| 148 | new | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 148 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 149 | final.Text.Contains | unresolved | None |
| 149 | measured.Text.Contains | unresolved | None |
| 150 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 150 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | final.Text.Contains | unresolved | None |
| 151 | final.Text.Contains | unresolved | None |
| 151 | final.Text.Contains | unresolved | None |
| 151 | final.Text.Contains | unresolved | None |
| 152 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 152 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 152 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | final.Text.Contains | unresolved | None |
| 153 | final.Text.Contains | unresolved | None |
| 153 | final.Text.Contains | unresolved | None |
| 154 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 154 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 154 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | final.Text.Contains | unresolved | None |
| 155 | final.Text.Contains | unresolved | None |
| 156 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 156 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary() |
| 156 | new | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 156 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | final.Text.Contains | unresolved | None |
| 157 | final.Text.Contains | unresolved | None |
| 159 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,ng,"level",state)).Color.ToString | unresolved | None |
| 159 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 160 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | fake.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 160 | fake.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 162 | window.Close | unresolved | None |
| 162 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(80) |
| 128 | local-declaration | 지역 변수를 선언합니다: var first=Snapshot(80); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: first=Snapshot(80) |
| 128 | local-declaration | 지역 변수를 선언합니다: var target=first.Points[2] with { WorkingJudge="OK",OriginalJudge="OK",WorkingXUm=2,WorkingYUm=-3,OriginalXUm=2,OriginalYUm=-3, IsMasked=false,IsProxy=false,IsMeasurementOffsetInitialized=false,IsMeasurementStateCleared=false, Bas |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: target=first.Points[2] with { WorkingJudge="OK",OriginalJudge="OK",WorkingXUm=2,WorkingYUm=-3,OriginalXUm=2,OriginalYUm=-3, IsMasked=false,IsProxy=false,IsMeasurementOffsetInitialized=false,IsMeasurementStateCleared=false, BaseXUm |
| 130 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 130 | assignment | 값을 대상에 대입합니다: OriginalJudge="OK" |
| 130 | assignment | 값을 대상에 대입합니다: WorkingXUm=2 |
| 130 | assignment | 값을 대상에 대입합니다: WorkingYUm=-3 |
| 130 | assignment | 값을 대상에 대입합니다: OriginalXUm=2 |
| 130 | assignment | 값을 대상에 대입합니다: OriginalYUm=-3 |
| 131 | assignment | 값을 대상에 대입합니다: IsMasked=false |
| 131 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 131 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 131 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 132 | assignment | 값을 대상에 대입합니다: BaseXUm=100 |
| 132 | assignment | 값을 대상에 대입합니다: BaseYUm=200 |
| 132 | assignment | 값을 대상에 대입합니다: CandidateXUm=999 |
| 132 | assignment | 값을 대상에 대입합니다: CandidateYUm=-999 |
| 132 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=90 |
| 132 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=80 |
| 134 | assignment | 값을 대상에 대입합니다: Version=900 |
| 134 | assignment | 값을 대상에 대입합니다: Points=[target] |
| 134 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=true |
| 134 | local-declaration | 지역 변수를 선언합니다: var state=first with{Version=900,Points=[target],HasFinalOffsetSnapshot=true, FinalOffsetFileName="QA_ONLY_reviewoffset.csv",FinalOffsetFilePath=@"C:\SyntheticOnly\QA_ONLY_reviewoffset.csv",FinalOffsetRowCount=1, FinalOffsetPoints |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: state=first with{Version=900,Points=[target],HasFinalOffsetSnapshot=true, FinalOffsetFileName="QA_ONLY_reviewoffset.csv",FinalOffsetFilePath=@"C:\SyntheticOnly\QA_ONLY_reviewoffset.csv",FinalOffsetRowCount=1, FinalOffsetPoints=new |
| 135 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="QA_ONLY_reviewoffset.csv" |
| 135 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath=@"C:\SyntheticOnly\QA_ONLY_reviewoffset.csv" |
| 135 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount=1 |
| 136 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(-12,34)}} |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(-12,34)}} |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-12,34) |
| 137 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=new HashSet<string>{target.Key} |
| 137 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=new HashSet<string>() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{target.Key} |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 138 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900) |
| 138 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?1120:1490 |
| 138 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?560:900 |
| 138 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 138 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 138 | local-declaration | 지역 변수를 선언합니다: var window=HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: window=HostRepresentativeView(view,theme=="Dark"?1120:1490,theme=="Dark"?560:900) |
| 139 | try | 예외 처리 범위입니다: try |
| 141 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=true |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([target.Key],target.Key)) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([target.Key],target.Key) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointErrorText") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointFinalOffsetText") |
| 143 | local-declaration | 지역 변수를 선언합니다: var measured=(TextBlock)view.FindName("PointErrorText"); |
| 143 | local-declaration | 지역 변수를 선언합니다: var final=(TextBlock)view.FindName("PointFinalOffsetText"); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: measured=(TextBlock)view.FindName("PointErrorText") |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: final=(TextBlock)view.FindName("PointFinalOffsetText") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_separate_deviation_and_canonical_saved_final",measured.Text.Contains("ΔX/Y")&&measured.Text.Contains("+2.000 / -3.000")&&final.Text.Contains("F X/Y -12.000 / +34.000")&&final.Text.Contains("µ… |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Text.Contains("ΔX/Y") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Text.Contains("+2.000 / -3.000") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("F X/Y -12.000 / +34.000") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("µm") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("999") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("100.000") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_both_lines_visible_full_width",measured.IsVisible&&final.IsVisible&&measured.ActualWidth>180&&final.ActualWidth>180&&final.ActualHeight>=final.FontSize) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_map_level_keeps_actual_deviation_not_large_saved_F",CManualInspectionDrawing.Level(target,state)==0&&((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,target,"level",state)).Color.To… |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(target,state) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,target,"level",state)).Color.ToString() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view,target,"level",state) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,$"dual-readout-{theme.ToLowerInvariant()}.png") |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 148 | assignment | 값을 대상에 대입합니다: Version=901 |
| 148 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(-50,-60)}} |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=901,FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(-50,-60)}}}) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(-50,-60)}} |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-50,-60) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_latest_saved_map_updates_without_point_array_change",ReferenceEquals(fake.Snapshot.Points,state.Points)&&final.Text.Contains("-50.000 / -60.000")&&measured.Text.Contains("+2.000 / -3.000")) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(fake.Snapshot.Points,state.Points) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("-50.000 / -60.000") |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Text.Contains("+2.000 / -3.000") |
| 150 | assignment | 값을 대상에 대입합니다: Version=902 |
| 150 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=false |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=902,HasFinalOffsetSnapshot=false}) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_unknown_final_never_falls_back_to_Base_candidate_or_raw",final.Text.Contains("확인 불가")&&!final.Text.Contains("100.000")&&!final.Text.Contains("2.000")&&!final.Text.Contains("999")) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("확인 불가") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("100.000") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("2.000") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("999") |
| 152 | assignment | 값을 대상에 대입합니다: Version=903 |
| 152 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=new HashSet<string>{target.Key} |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=903,FinalInitializedPointKeys=new HashSet<string>{target.Key}}) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{target.Key} |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_initialized_saved_row_is_absence_not_numeric_zero",final.Text.Contains("값 없음")&&final.Text.Contains("초기화")&&!final.Text.Contains("0.000")) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("값 없음") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("초기화") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("0.000") |
| 154 | assignment | 값을 대상에 대입합니다: Version=904 |
| 154 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=new HashSet<string>() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=904,FinalAppliedPointKeys=new HashSet<string>()}) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_saved_value_requires_applied_row_evidence",final.Text.Contains("저장값 없음")&&!final.Text.Contains("12.000")) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("저장값 없음") |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("12.000") |
| 156 | assignment | 값을 대상에 대입합니다: Version=905 |
| 156 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(0,0)}} |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=905,FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(0,0)}}}) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>{{target.Key,new(0,0)}} |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_actual_saved_zero_remains_numeric_zero",final.Text.Contains("0.000 / 0.000")&&!final.Text.Contains("없음")) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("0.000 / 0.000") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Text.Contains("없음") |
| 158 | assignment | 값을 대상에 대입합니다: WorkingJudge="NG" |
| 158 | local-declaration | 지역 변수를 선언합니다: var ng=target with{WorkingJudge="NG"}; |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: ng=target with{WorkingJudge="NG"} |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_NG_stays_red_independent_of_saved_F",((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,ng,"level",state)).Color.ToString()=="#FFD16776") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,ng,"level",state)).Color.ToString() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view,ng,"level",state) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test($"saved_readout_{theme}_readout_never_dispatches_controller_or_mutates_raw",fake.Calls.Count==0&&fake.Snapshot.Points.Single().OriginalXUm==2&&fake.Snapshot.Points.Single().WorkingYUm==-3) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Single() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Single() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 162 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSavedFinalReadoutChecks"]
 N0["L126 foreach"]
 M -->|포함| N0
 N1["L139 try"]
 N0 -->|포함| N1
 N2["L162 finally"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
