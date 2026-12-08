# tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | b20896375dabe3736da95359c1b0f283c38b1c21f1a251734bbe3c29d017d223 |
| 파일 분류 | code |
| 원본 크기/행 | 30,005 bytes / 256 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/4edca6e1f3c864702e55.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 13–256 | Program |
| HoldingCopyController | ClassDeclaration | 146–155 | HoldingCopyController:IManualInspectionController |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RepresentativeApply | MethodDeclaration | L15–27 | int Program.RepresentativeApply() |
| RepresentativeApplyState | MethodDeclaration | L29–34 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.RepresentativeApplyState() |
| HostRepresentativeView | MethodDeclaration | L36–39 | Window Program.HostRepresentativeView(Drilling.UI.Views.CManualInspectionView, double, double) |
| RunRepresentativeConfirmationChecks | MethodDeclaration | L40–84 | void Program.RunRepresentativeConfirmationChecks(System.Collections.Generic.List<object>) |
| Find | LocalFunctionStatement | L43–43 | T Find<T>(string) |
| ClickCopy | LocalFunctionStatement | L44–44 | void ClickCopy() |
| SelectCopy | LocalFunctionStatement | L45–50 | void SelectCopy() |
| RunManualInputChecks | MethodDeclaration | L86–115 | void Program.RunManualInputChecks(System.Collections.Generic.List<object>) |
| Input | LocalFunctionStatement | L90–90 | void Input() |
| RunActualCopyConfirmationThemes | MethodDeclaration | L117–133 | void Program.RunActualCopyConfirmationThemes() |
| RunCopyPendingWriteChecks | MethodDeclaration | L135–144 | void Program.RunCopyPendingWriteChecks() |
| _release | FieldDeclaration | L148–148 | System.Threading.Tasks.TaskCompletionSource Program.HoldingCopyController._release |
| Snapshot | PropertyDeclaration | L149–149 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.HoldingCopyController.Snapshot |
| get_Snapshot | GetAccessorDeclaration | L149–149 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.HoldingCopyController.Snapshot.get |
| set_Snapshot | SetAccessorDeclaration | L149–149 | void Program.HoldingCopyController.Snapshot.set |
| Changed | EventFieldDeclaration | L150–150 | System.EventHandler? Program.HoldingCopyController.Changed |
| Calls | FieldDeclaration | L151–151 | int Program.HoldingCopyController.Calls |
| ExecuteAsync | MethodDeclaration | L152–153 | System.Threading.Tasks.Task Program.HoldingCopyController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| Complete | MethodDeclaration | L154–154 | void Program.HoldingCopyController.Complete() |
| RunManualContextChecks | MethodDeclaration | L157–230 | void Program.RunManualContextChecks(System.Collections.Generic.List<object>) |
| Centre | LocalFunctionStatement | L210–210 | Point Centre() |
| RunRealNumericKeypadChecks | MethodDeclaration | L232–255 | void Program.RunRealNumericKeypadChecks(System.Collections.Generic.List<object>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RepresentativeApply` · L15–27

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:15–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L15-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.RepresentativeApply() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 18 | RunRepresentativeConfirmationChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | RunActualCopyConfirmationThemes | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | RunCopyPendingWriteChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | RunManualInputChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | RunManualContextChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | RunRealNumericKeypadChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 21 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 21 | Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 21 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 21 | System.Security.Cryptography.SHA256.HashData | candidate | OverloadResolutionFailure |
| 21 | File.ReadAllBytes | unresolved | None |
| 21 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 22 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 22 | Path.Combine | resolved | string System.IO.Path.Combine(params System.ReadOnlySpan<string>) |
| 23 | Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(common))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 23 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 23 | System.Security.Cryptography.SHA256.HashData | candidate | OverloadResolutionFailure |
| 23 | File.ReadAllBytes | unresolved | None |
| 24 | File.WriteAllText | unresolved | None |
| 24 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 24 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 25 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 26 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 17 | local-declaration | 지역 변수를 선언합니다: var observations=new List<object>(); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: observations=new List<object>() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRepresentativeConfirmationChecks(observations) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunActualCopyConfirmationThemes() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCopyPendingWriteChecks() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunManualInputChecks(observations) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunManualContextChecks(observations) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRealNumericKeypadChecks(observations) |
| 18 | try | 예외 처리 범위입니다: try |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("representative_apply_unexpected_exception",false,error.ToString()) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 19 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 20 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Popup/CValueInputDi |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Popup/CValueInputDialog |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(file=>file,file=>Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file))) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,file)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,file) |
| 21 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs")) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs") |
| 22 | local-declaration | 지역 변수를 선언합니다: var common=Path.GetFullPath(Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs")); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: common=Path.GetFullPath(Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs")) |
| 23 | assignment | 값을 대상에 대입합니다: hashes["../Drilling.Common/Managers/CRecipeManager.cs"]=Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(common))).ToLowerInvariant() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(common))).ToLowerInvariant() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(common))) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Security.Cryptography.SHA256.HashData(File.ReadAllBytes(common)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(common) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-representative-apply-results.json") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-representative-apply-results.json"),JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope=… |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Source-linked actual WPF Manual controls and actual numeric keypad; actual Com… |
| 25 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Representative apply UI: {Checks.Count-_failures}/{Checks.Count}") |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RepresentativeApply"]
 N0["L18 try"]
 M -->|포함| N0
 N1["L19 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RepresentativeApplyState` · L29–34

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:29–34](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L29-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.RepresentativeApplyState() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | FinalOffsetFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | source.Points.Select(point=>point.Key==first.Key?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,OriginalJudge="OK",OriginalXUm=3,OriginalYUm=-2, ReferenceFinalXUm=3,ReferenceFinalYUm=-2,ReferenceValueKind="MEASURED",ReferenceValueJudge="OK",ReferenceValueUnavailableReason=""}:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 32 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinalOffsetFixture() |
| 31 | local-declaration | 지역 변수를 선언합니다: var source=FinalOffsetFixture(); |
| 31 | local-declaration | 지역 변수를 선언합니다: var first=source.Points[0]; |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: source=FinalOffsetFixture() |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: first=source.Points[0] |
| 32 | assignment | 값을 대상에 대입합니다: Version=500 |
| 32 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 32 | assignment | 값을 대상에 대입합니다: WorkingXUm=3 |
| 32 | assignment | 값을 대상에 대입합니다: WorkingYUm=-2 |
| 32 | assignment | 값을 대상에 대입합니다: OriginalJudge="OK" |
| 32 | assignment | 값을 대상에 대입합니다: OriginalXUm=3 |
| 32 | assignment | 값을 대상에 대입합니다: OriginalYUm=-2 |
| 32 | assignment | 값을 대상에 대입합니다: Points=source.Points.Select(point=>point.Key==first.Key?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,OriginalJudge="OK",OriginalXUm=3,OriginalYUm=-2, ReferenceFinalXUm=3,ReferenceFinalYUm=-2,ReferenceValueKind="MEASURED |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.Key==first.Key?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,OriginalJudge="OK",OriginalXUm=3,OriginalYUm=-2, ReferenceFinalXUm=3,ReferenceFinalYUm=-2,ReferenceValueKind="MEASU… |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.Key==first.Key?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,OriginalJudge="OK",OriginalXUm=3,OriginalYUm=-2, ReferenceFinalXUm=3,ReferenceFinalYUm=-2,ReferenceValueKind="MEASU… |
| 32 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key==first.Key?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,OriginalJudge="OK",OriginalXUm=3,OriginalYUm=-2, ReferenceFinalXUm=3,ReferenceFinalYUm=-2,ReferenceValueKind="MEASURED",ReferenceValueJudge="OK",Referenc |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return source with{Version=500,Points=source.Points.Select(point=>point.Key==first.Key?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,OriginalJudge="OK",OriginalXUm=3,OriginalYUm=-2, ReferenceFinalXUm=3,ReferenceFinalYUm= |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=3 |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-2 |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="MEASURED" |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceValueJudge="OK" |
| 33 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `HostRepresentativeView` · L36–39

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:36–39](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L36-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Window Program.HostRepresentativeView(Drilling.UI.Views.CManualInspectionView, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Window |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | Drilling.UI.Views.CManualInspectionView | None | False /  |
| width | double | None | True / 1490 |
| height | double | None | True / 900 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 38 | new Window | unresolved | None |
| 38 | host.Show | unresolved | None |
| 38 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | assignment | 값을 대상에 대입합니다: Width=width |
| 38 | assignment | 값을 대상에 대입합니다: Height=height |
| 38 | assignment | 값을 대상에 대입합니다: Content=view |
| 38 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 38 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 38 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 38 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 38 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=width,Height=height,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Show() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 38 | local-declaration | 지역 변수를 선언합니다: var host=new Window{Width=width,Height=height,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 38 | return | 호출자에게 값 또는 제어를 반환합니다: return host; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: host=new Window{Width=width,Height=height,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunRepresentativeConfirmationChecks` · L40–84

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:40–84](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L40-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunRepresentativeConfirmationChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 42 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | RepresentativeApplyState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 42 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 42 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | SelectCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | new List<(string Title,string Text,string Button)> | resolved | System.Collections.Generic.List<(string Title, string Text, string Button)>.List() |
| 51 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 52 | confirmations.Add | resolved | void System.Collections.Generic.List<(string Title, string Text, string Button)>.Add((string Title, string Text, string Button)) |
| 52 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 54 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | confirmations[0].Text.Contains | resolved | bool string.Contains(string) |
| 54 | confirmations[0].Text.Contains | resolved | bool string.Contains(string) |
| 54 | confirmations[0].Text.Contains | resolved | bool string.Contains(string) |
| 54 | confirmations[0].Title.Contains | resolved | bool string.Contains(string) |
| 55 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | confirmations[0].Text.Contains | resolved | bool string.Contains(string) |
| 55 | confirmations[0].Text.Contains | resolved | bool string.Contains(string) |
| 56 | confirmations.Add | resolved | void System.Collections.Generic.List<(string Title, string Text, string Button)>.Add((string Title, string Text, string Button)) |
| 56 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | fake.Calls[^1].Request.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 58 | fake.Calls[^1].Request.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 59 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 59 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Find<TextBlock>("MessageText").Text.Contains | unresolved | None |
| 60 | Find<TextBlock> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 61 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | SelectCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 62 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | SelectCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 64 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | OverloadResolutionFailure |
| 65 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 70 | fake.Snapshot.Points.Select(point=>request.Keys.Contains(point.Key)?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,ReferenceFinalXUm=3,ReferenceFinalYUm=-2,IsProxy=true,ReferenceKey=state.Points[0].Key,IsMeasurementOffsetInitialized=false,IsMeasurementStateCleared=false}:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 70 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 70 | request.Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 72 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Find<CManualInspectionMapControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | projected.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 74 | projected.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 75 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | state.Points.Select((point,index)=>index==0?point with{WorkingJudge="NG",ReferenceValueJudge="NG"}:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 76 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 76 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 76 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | SelectCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | ngDescription.Contains | resolved | bool string.Contains(string) |
| 78 | ngDescription.Contains | resolved | bool string.Contains(string) |
| 79 | state.Points.Select((point,index)=>index==0?point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,ReferenceValueJudge="UNMEASURED", ReferenceFinalXUm=null,ReferenceFinalYUm=null,ReferenceValueUnavailableReason="빈 측정 상태",CanCopyReferenceState=true,HasAppliedOffset=false,IsMeasurementOffsetInitialized=true}:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 79 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 81 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 81 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | SelectCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | ClickCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | emptyDescription.Contains | resolved | bool string.Contains(string) |
| 83 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 83 | host.Close | unresolved | None |
| 83 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 42 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RepresentativeApplyState() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 42 | local-declaration | 지역 변수를 선언합니다: var state=RepresentativeApplyState(); |
| 42 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 42 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 42 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: state=RepresentativeApplyState() |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectCopy() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(string Title,string Text,string Button)>() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 51 | local-declaration | 지역 변수를 선언합니다: var confirmations=new List<(string Title,string Text,string Button)>(); |
| 51 | local-declaration | 지역 변수를 선언합니다: var raw=JsonSerializer.Serialize(state.Points); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: confirmations=new List<(string Title,string Text,string Button)>() |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: raw=JsonSerializer.Serialize(state.Points) |
| 52 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(title,text,button)=>{confirmations.Add((title,text,button));return false;} |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations.Add((title,text,button)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_popup_cancel_is_inert_before_dispatch",confirmations.Count==1&&fake.Calls.Count==0&&JsonSerializer.Serialize(fake.Snapshot.Points)==raw) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(fake.Snapshot.Points) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_popup_names_reference_target_count_and_storage_effect",confirmations[0].Text.Contains(state.Points[0].Key)&&confirmations[0].Text.Contains("2")&&confirmations[0].Text.Contains("저장")&&confirmations[0].Title.Con… |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations[0].Text.Contains(state.Points[0].Key) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations[0].Text.Contains("2") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations[0].Text.Contains("저장") |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations[0].Title.Contains("대표") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_popup_explains_non_motion_and_original_measurement_preservation",confirmations[0].Text.Contains("이동")&&confirmations[0].Text.Contains("원측정")) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations[0].Text.Contains("이동") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations[0].Text.Contains("원측정") |
| 56 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(title,text,button)=>{confirmations.Add((title,text,button));ClickCopy();return true;} |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations.Add((title,text,button)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 56 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 56 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_popup_nested_second_click_does_not_dispatch_twice",fake.Calls.Count==before+1&&confirmations.Count==2&&fake.Calls[^1].Action==EN_MANUAL_INSPECTION_UI_ACTION.CopyReference) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_accepted_request_freezes_reference_targets_and_current_version",fake.Calls[^1].Request.ReferenceKey==state.Points[0].Key&&fake.Calls[^1].Request.Keys.ToHashSet().SetEquals([state.Points[1].Key,state.Points[2].… |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.Keys.ToHashSet().SetEquals([state.Points[1].Key,state.Points[2].Key]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.Keys.ToHashSet() |
| 59 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 59 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{fake.Replace(state with{Version=501});return true;} |
| 59 | assignment | 값을 대상에 대입합니다: Version=501 |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=501}) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_popup_external_version_change_rejects_stale_accept",fake.Calls.Count==before&&Find<TextBlock>("MessageText").Text.Contains("기준")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("MessageText").Text.Contains("기준") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<TextBlock>("MessageText") |
| 61 | assignment | 값을 대상에 대입합니다: state=state with{Version=502} |
| 61 | assignment | 값을 대상에 대입합니다: Version=502 |
| 61 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectCopy() |
| 62 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{view.DataContext=other;return true;} |
| 62 | assignment | 값을 대상에 대입합니다: view.DataContext=other |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 62 | local-declaration | 지역 변수를 선언합니다: var other=new FakeController(state); |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: other=new FakeController(state) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_popup_controller_replaced_at_same_version_is_rejected",fake.Calls.Count==before&&other.Calls.Count==0) |
| 64 | assignment | 값을 대상에 대입합니다: view.DataContext=fake |
| 64 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>throw new InvalidOperationException("synthetic confirm failure") |
| 64 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectCopy() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("synthetic confirm failure") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 64 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("synthetic confirm failure") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_popup_exception_restores_idle_controls_without_dispatch",fake.Calls.Count==before&&!Field<bool>(view,"_actionConfirmationPending")&&Find<Button>("CopyReferenceButton").IsEnabled) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_actionConfirmationPending") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("CopyReferenceButton") |
| 66 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>true |
| 66 | assignment | 값을 대상에 대입합니다: fake.OnExecute=(action,request)=> { if(action!=EN_MANUAL_INSPECTION_UI_ACTION.CopyReference)return; fake.Replace(fake.Snapshot with{Version=503, Points=fake.Snapshot.Points.Select(point=>request.Keys.Contains(point.Key)?point with |
| 68 | if | 조건에 따라 분기합니다: if (action!=EN_MANUAL_INSPECTION_UI_ACTION.CopyReference) |
| 68 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 69 | assignment | 값을 대상에 대입합니다: Version=503 |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=503, Points=fake.Snapshot.Points.Select(point=>request.Keys.Contains(point.Key)?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,ReferenceFinalXUm=3,ReferenceFinalYUm=-2,IsP… |
| 70 | assignment | 값을 대상에 대입합니다: Points=fake.Snapshot.Points.Select(point=>request.Keys.Contains(point.Key)?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,ReferenceFinalXUm=3,ReferenceFinalYUm=-2,IsProxy=true,ReferenceKey=state.Points[0].Key,IsMeasuremen |
| 70 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 70 | assignment | 값을 대상에 대입합니다: WorkingXUm=3 |
| 70 | assignment | 값을 대상에 대입합니다: WorkingYUm=-2 |
| 70 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=3 |
| 70 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-2 |
| 70 | assignment | 값을 대상에 대입합니다: IsProxy=true |
| 70 | assignment | 값을 대상에 대입합니다: ReferenceKey=state.Points[0].Key |
| 70 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 70 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(point=>request.Keys.Contains(point.Key)?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,ReferenceFinalXUm=3,ReferenceFinalYUm=-2,IsProxy=true,ReferenceKey=state.Points[0].Key,IsMeasure… |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select(point=>request.Keys.Contains(point.Key)?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,ReferenceFinalXUm=3,ReferenceFinalYUm=-2,IsProxy=true,ReferenceKey=state.Points[0].Key,IsMeasure… |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Keys.Contains(point.Key) |
| 70 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.Keys.Contains(point.Key)?point with{WorkingJudge="OK",WorkingXUm=3,WorkingYUm=-2,ReferenceFinalXUm=3,ReferenceFinalYUm=-2,IsProxy=true,ReferenceKey=state.Points[0].Key,IsMeasurementOffsetInitialized=false,IsMeasurementStat |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<CManualInspectionMapControl>("PositionMap") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all") |
| 73 | local-declaration | 지역 변수를 선언합니다: var map=Find<CManualInspectionMapControl>("PositionMap"); |
| 73 | local-declaration | 지역 변수를 선언합니다: var projected=Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all"); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: map=Find<CManualInspectionMapControl>("PositionMap") |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: projected=Field<IReadOnlyList<CManualInspectionUiPoint>>(map,"_all") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_working_reply_updates_measurement_map_without_saving_csv",projected.Single(point=>point.Key==state.Points[1].Key).WorkingXUm==3&&projected.Single(point=>point.Key==state.Points[1].Key).WorkingYUm==-2&&fake.Sna… |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projected.Single(point=>point.Key==state.Points[1].Key) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: projected.Single(point=>point.Key==state.Points[1].Key) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_view_never_fabricates_original_raw_from_saved_reply",fake.Snapshot.Points[1].OriginalJudge==state.Points[1].OriginalJudge&&fake.Snapshot.Points[1].OriginalXUm==state.Points[1].OriginalXUm) |
| 76 | assignment | 값을 대상에 대입합니다: state=state with{Version=504,Points=state.Points.Select((point,index)=>index==0?point with{WorkingJudge="NG",ReferenceValueJudge="NG"}:point).ToArray()} |
| 76 | assignment | 값을 대상에 대입합니다: Version=504 |
| 76 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select((point,index)=>index==0?point with{WorkingJudge="NG",ReferenceValueJudge="NG"}:point).ToArray() |
| 76 | assignment | 값을 대상에 대입합니다: WorkingJudge="NG" |
| 76 | assignment | 값을 대상에 대입합니다: ReferenceValueJudge="NG" |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point,index)=>index==0?point with{WorkingJudge="NG",ReferenceValueJudge="NG"}:point).ToArray() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point,index)=>index==0?point with{WorkingJudge="NG",ReferenceValueJudge="NG"}:point) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectCopy() |
| 76 | conditional-expression | 조건에 따라 결과식을 선택합니다: index==0?point with{WorkingJudge="NG",ReferenceValueJudge="NG"}:point |
| 77 | assignment | 값을 대상에 대입합니다: fake.OnExecute=null |
| 77 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,text,_)=>{ngDescription=text;return true;} |
| 77 | assignment | 값을 대상에 대입합니다: ngDescription=text |
| 77 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 77 | local-declaration | 지역 변수를 선언합니다: string ngDescription=""; |
| 77 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: ngDescription="" |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_ng_reference_still_requires_confirm_and_describes_state_only",fake.Calls.Count==before+1&&ngDescription.Contains("NG")&&ngDescription.Contains("보정 저장 대상에서는 제외")&&fake.Snapshot.FinalOffsetRevisionId==state.Fina… |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ngDescription.Contains("NG") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ngDescription.Contains("보정 저장 대상에서는 제외") |
| 79 | assignment | 값을 대상에 대입합니다: Version=505 |
| 79 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 79 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 79 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 79 | assignment | 값을 대상에 대입합니다: ReferenceValueJudge="UNMEASURED" |
| 79 | assignment | 값을 대상에 대입합니다: state=state with{Version=505,Points=state.Points.Select((point,index)=>index==0?point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,ReferenceValueJudge="UNMEASURED", ReferenceFinalXUm=null,ReferenceFinalYUm=null,R |
| 79 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select((point,index)=>index==0?point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,ReferenceValueJudge="UNMEASURED", ReferenceFinalXUm=null,ReferenceFinalYUm=null,ReferenceValueUnavailableReaso |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point,index)=>index==0?point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,ReferenceValueJudge="UNMEASURED", ReferenceFinalXUm=null,ReferenceFinalYUm=null,ReferenceValueUnavailableRe… |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point,index)=>index==0?point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,ReferenceValueJudge="UNMEASURED", ReferenceFinalXUm=null,ReferenceFinalYUm=null,ReferenceValueUnavailableRe… |
| 79 | conditional-expression | 조건에 따라 결과식을 선택합니다: index==0?point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,ReferenceValueJudge="UNMEASURED", ReferenceFinalXUm=null,ReferenceFinalYUm=null,ReferenceValueUnavailableReason="빈 측정 상태",CanCopyReferenceState=true,Has |
| 80 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 80 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 80 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="빈 측정 상태" |
| 80 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=true |
| 80 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 80 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 81 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,text,_)=>{emptyDescription=text;return true;} |
| 81 | assignment | 값을 대상에 대입합니다: emptyDescription=text |
| 81 | assignment | 값을 대상에 대입합니다: before=fake.Calls.Count |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectCopy() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClickCopy() |
| 81 | local-declaration | 지역 변수를 선언합니다: string emptyDescription=""; |
| 81 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: emptyDescription="" |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_unmeasured_reference_confirms_state_only_without_inventing_numeric_value",fake.Calls.Count==before+1&&emptyDescription.Contains("빈 측정")&&fake.Snapshot.Points[0].WorkingXUm is null&&fake.Snapshot.FinalOffsetRev… |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: emptyDescription.Contains("빈 측정") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{copyConfirmations=confirmations.Count,copyCalls=fake.Calls.Count}) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRepresentativeConfirmationChecks"]
 N0["L68 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Find` · L43–43

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | T Find<T>(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | T |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | view.FindName | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ClickCopy` · L44–44

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L44-L44)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void ClickCopy() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 44 | Find<Button>("CopyReferenceButton").RaiseEvent | unresolved | None |
| 44 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | new RoutedEventArgs | unresolved | None |
| 44 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("CopyReferenceButton").RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("CopyReferenceButton") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectCopy` · L45–50

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:45–50](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L45-L50)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void SelectCopy() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 47 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 48 | Invoke | candidate | OverloadResolutionFailure |
| 48 | new RoutedEventArgs | unresolved | None |
| 49 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 49 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[0].Key],state.Points[0].Key)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[0].Key],state.Points[0].Key) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[1].Key,state.Points[2].Key],state.Points[1].Key)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[1].Key,state.Points[2].Key],state.Points[1].Key) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunManualInputChecks` · L86–115

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:86–115](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L86-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunManualInputChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | RepresentativeApplyState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 88 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 88 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | new List<(string Prompt,string Initial)> | resolved | System.Collections.Generic.List<(string Prompt, string Initial)>.List() |
| 89 | new Queue<string?> | resolved | System.Collections.Generic.Queue<string?>.Queue() |
| 91 | prompts.Add | resolved | void System.Collections.Generic.List<(string Prompt, string Initial)>.Add((string Prompt, string Initial)) |
| 91 | entered.Dequeue | resolved | string? System.Collections.Generic.Queue<string?>.Dequeue() |
| 92 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 92 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | prompts.Clear | resolved | void System.Collections.Generic.List<(string Prompt, string Initial)>.Clear() |
| 93 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 93 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 93 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | prompts.Clear | resolved | void System.Collections.Generic.List<(string Prompt, string Initial)>.Clear() |
| 94 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 94 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 94 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | fake.Calls[0].Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 96 | prompts.All | resolved | bool System.Collections.Generic.IEnumerable<(string Prompt, string Initial)>.All<(string Prompt, string Initial)>(System.Func<(string Prompt, string Initial), bool>) |
| 96 | entry.Prompt.Contains | resolved | bool string.Contains(string) |
| 97 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | fake.Calls.All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.All<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>(System.Func<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request), bool>) |
| 100 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 100 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 100 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 103 | state.Points.Select(p=>p.Key==point.Key?emptyPoint:p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 103 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 103 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | prompts.Clear | resolved | void System.Collections.Generic.List<(string Prompt, string Initial)>.Clear() |
| 103 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 103 | entered.Enqueue | resolved | void System.Collections.Generic.Queue<string?>.Enqueue(string?) |
| 103 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | prompts.All | resolved | bool System.Collections.Generic.IEnumerable<(string Prompt, string Initial)>.All<(string Prompt, string Initial)>(System.Func<(string Prompt, string Initial), bool>) |
| 105 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | fake.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 106 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 106 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 108 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 110 | ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 110 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 112 | Input | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 114 | fake.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 114 | host.Close | unresolved | None |
| 114 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RepresentativeApplyState() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 88 | local-declaration | 지역 변수를 선언합니다: var state=RepresentativeApplyState(); |
| 88 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 88 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 88 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: state=RepresentativeApplyState() |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(string Prompt,string Initial)>() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Queue<string?>() |
| 89 | local-declaration | 지역 변수를 선언합니다: var point=state.Points[1]; |
| 89 | local-declaration | 지역 변수를 선언합니다: var prompts=new List<(string Prompt,string Initial)>(); |
| 89 | local-declaration | 지역 변수를 선언합니다: var entered=new Queue<string?>(); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: point=state.Points[1] |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: prompts=new List<(string Prompt,string Initial)>() |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: entered=new Queue<string?>() |
| 91 | assignment | 값을 대상에 대입합니다: view.NumericInputForTesting=(prompt,initial)=>{prompts.Add((prompt,initial));return entered.Dequeue();} |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: prompts.Add((prompt,initial)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Dequeue() |
| 91 | return | 호출자에게 값 또는 제어를 반환합니다: return entered.Dequeue(); |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue(null) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_cancel_x_does_not_ask_y_or_change_work",prompts.Count==1&&fake.Calls.Count==0) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: prompts.Clear() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue("12.5") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue(null) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_cancel_y_does_not_commit_partial_x",prompts.Count==2&&fake.Calls.Count==0) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: prompts.Clear() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue("12.5") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue("-7.25") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_confirm_dispatches_one_force_action_with_explicit_design_um",fake.Calls.Count==1&&fake.Calls[0].Action==EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement &&fake.Calls[0].Request.Keys.SequenceEqual([point.Key])… |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.Keys.SequenceEqual([point.Key]) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: prompts.All(entry=>entry.Prompt.Contains("µm")) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entry.Prompt.Contains("µm") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_confirm_never_dispatches_motion_measurement_or_apply",fake.Calls.All(call=>call.Action==EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.All(call=>call.Action==EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement) |
| 98 | foreach | 컬렉션 요소를 순회합니다: foreach (var invalid in new[]{"","NaN","Infinity","not-a-number"}) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue(invalid) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue("1") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_invalid_input_is_not_invented_zero_"+(invalid.Length==0?"blank":invalid),fake.Calls.Count==before) |
| 100 | conditional-expression | 조건에 따라 결과식을 선택합니다: invalid.Length==0?"blank":invalid |
| 100 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 102 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 102 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 102 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 102 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 102 | assignment | 값을 대상에 대입합니다: OriginalXUm=null |
| 102 | assignment | 값을 대상에 대입합니다: OriginalYUm=null |
| 102 | local-declaration | 지역 변수를 선언합니다: var emptyPoint=point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,OriginalXUm=null,OriginalYUm=null}; |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: emptyPoint=point with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,OriginalXUm=null,OriginalYUm=null} |
| 103 | assignment | 값을 대상에 대입합니다: Version=505 |
| 103 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select(p=>p.Key==point.Key?emptyPoint:p).ToArray() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=505,Points=state.Points.Select(p=>p.Key==point.Key?emptyPoint:p).ToArray()}) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(p=>p.Key==point.Key?emptyPoint:p).ToArray() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(p=>p.Key==point.Key?emptyPoint:p) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: prompts.Clear() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue("0") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Enqueue("0") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==point.Key?emptyPoint:p |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_missing_values_start_blank_and_explicit_typed_zero_is_allowed",prompts.All(entry=>entry.Initial=="")&&fake.Calls[^1].Request.ForcedXUm==0&&fake.Calls[^1].Request.ForcedYUm==0) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: prompts.All(entry=>entry.Initial=="") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_explicit_zero_does_not_create_original_camera_raw",fake.Snapshot.Points.Single(p=>p.Key==point.Key).OriginalXUm is null) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Single(p=>p.Key==point.Key) |
| 106 | assignment | 값을 대상에 대입합니다: view.NumericInputForTesting=(_,_)=>{axis++;if(axis==1)fake.Replace(fake.Snapshot with{Version=506});return "1";} |
| 106 | assignment | 값을 대상에 대입합니다: Version=506 |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with{Version=506}) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 106 | if | 조건에 따라 분기합니다: if (axis==1) |
| 106 | local-declaration | 지역 변수를 선언합니다: var beforeStale=fake.Calls.Count; |
| 106 | local-declaration | 지역 변수를 선언합니다: var axis=0; |
| 106 | return | 호출자에게 값 또는 제어를 반환합니다: return "1"; |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: beforeStale=fake.Calls.Count |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: axis=0 |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_external_source_change_rejects_pair_before_dispatch",fake.Calls.Count==beforeStale) |
| 108 | assignment | 값을 대상에 대입합니다: axis=0 |
| 108 | assignment | 값을 대상에 대입합니다: view.NumericInputForTesting=(_,_)=>{axis++;if(axis==1)view.DataContext=changedController;return "1";} |
| 108 | assignment | 값을 대상에 대입합니다: view.DataContext=changedController |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(fake.Snapshot) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 108 | if | 조건에 따라 분기합니다: if (axis==1) |
| 108 | local-declaration | 지역 변수를 선언합니다: var changedController=new FakeController(fake.Snapshot); |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return "1"; |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: changedController=new FakeController(fake.Snapshot) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_controller_swap_at_same_version_cannot_dispatch_into_new_controller",fake.Calls.Count==beforeStale&&changedController.Calls.Count==0) |
| 110 | assignment | 값을 대상에 대입합니다: view.DataContext=fake |
| 110 | assignment | 값을 대상에 대입합니다: view.NumericInputForTesting=(_,_)=>{numericCalls++;if(numericCalls==1)((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter().GetResult();return "2";} |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter().GetResult() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 110 | if | 조건에 따라 분기합니다: if (numericCalls==1) |
| 110 | local-declaration | 지역 변수를 선언합니다: var numericCalls=0; |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return "2"; |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: numericCalls=0 |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_nested_double_open_is_blocked_during_modal_pair",numericCalls==2&&fake.Calls.Count==beforeStale+1&&!Field<bool>(view,"_actionConfirmationPending")) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_actionConfirmationPending") |
| 112 | assignment | 값을 대상에 대입합니다: view.NumericInputForTesting=(_,_)=>throw new InvalidOperationException("synthetic keypad failure") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("synthetic keypad failure") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Input() |
| 112 | local-declaration | 지역 변수를 선언합니다: var beforeError=fake.Calls.Count; |
| 112 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("synthetic keypad failure") |
| 112 | variable-initializer | 변수의 초기값을 지정합니다: beforeError=fake.Calls.Count |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_exception_restores_idle_without_partial_dispatch",fake.Calls.Count==beforeError&&!Field<bool>(view,"_actionConfirmationPending")) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_actionConfirmationPending") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{typedCalls=fake.Calls.Count,typedAction="ForceMeasurement",sourceRawUntouched=fake.Snapshot.Points.Single(p=>p.Key==point.Key).OriginalXUm is null}) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Single(p=>p.Key==point.Key) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunManualInputChecks"]
 N0["L98 foreach"]
 M -->|포함| N0
 N1["L106 if"]
 M -->|포함| N1
 N2["L108 if"]
 M -->|포함| N2
 N3["L110 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Input` · L90–90

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Input() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 90 | ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 90 | ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 90 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter().GetResult() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version)!).GetAwaiter() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"InputMeasurementValues",point.Key,fake.Snapshot.Version) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunActualCopyConfirmationThemes` · L117–133

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:117–133](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L117-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunActualCopyConfirmationThemes() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 121 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | RepresentativeApplyState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 121 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 121 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 122 | Invoke | candidate | OverloadResolutionFailure |
| 122 | new RoutedEventArgs | unresolved | None |
| 123 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 123 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | _application.Dispatcher.BeginInvoke | unresolved | None |
| 124 | new Action | unresolved | None |
| 126 | _application.Windows.Cast<Window>().Single | unresolved | None |
| 126 | _application.Windows.Cast<Window> | unresolved | None |
| 127 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | ((SolidColorBrush)popup.Background).Color.ToString | unresolved | None |
| 127 | ResourceColor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Render | candidate | OverloadResolutionFailure |
| 128 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 130 | ((Button)view.FindName("CopyReferenceButton")).RaiseEvent | unresolved | None |
| 130 | view.FindName | unresolved | None |
| 130 | new RoutedEventArgs | unresolved | None |
| 130 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | host.Close | unresolved | None |
| 131 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 119 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 121 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RepresentativeApplyState() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 121 | local-declaration | 지역 변수를 선언합니다: var state=RepresentativeApplyState(); |
| 121 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 121 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 121 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: state=RepresentativeApplyState() |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[0].Key],state.Points[0].Key)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[0].Key],state.Points[0].Key) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[1].Key,state.Points[2].Key],state.Points[1].Key)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[1].Key,state.Points[2].Key],state.Points[1].Key) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 123 | local-declaration | 지역 변수를 선언합니다: var observed=false; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: observed=false |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Dispatcher.BeginInvoke(System.Windows.Threading.DispatcherPriority.Loaded,new Action(()=> { var popup=_application.Windows.Cast<Window>().Single(window=>window.Title=="대표 편차 복사 확인");observed=true; Test("real… |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(()=> { var popup=_application.Windows.Cast<Window>().Single(window=>window.Title=="대표 편차 복사 확인");observed=true; Test("real_copy_confirmation_inherits_current_theme_"+theme,((SolidColorBrush)popup.Background).C… |
| 126 | assignment | 값을 대상에 대입합니다: observed=true |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Windows.Cast<Window>().Single(window=>window.Title=="대표 편차 복사 확인") |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Windows.Cast<Window>() |
| 126 | local-declaration | 지역 변수를 선언합니다: var popup=_application.Windows.Cast<Window>().Single(window=>window.Title=="대표 편차 복사 확인"); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: popup=_application.Windows.Cast<Window>().Single(window=>window.Title=="대표 편차 복사 확인") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("real_copy_confirmation_inherits_current_theme_"+theme,((SolidColorBrush)popup.Background).Color.ToString()==ResourceColor("PanelBackgroundBrush")) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)popup.Background).Color.ToString() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResourceColor("PanelBackgroundBrush") |
| 128 | assignment | 값을 대상에 대입합니다: popup.DialogResult=false |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(popup,"representative-confirm-"+theme.ToLowerInvariant()+".png") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("CopyReferenceButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("real_copy_confirmation_cancel_never_dispatches_or_edits_"+theme,observed&&fake.Calls.Count==0&&fake.Snapshot==state) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunActualCopyConfirmationThemes"]
 N0["L119 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunCopyPendingWriteChecks` · L135–144

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:135–144](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L135-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunCopyPendingWriteChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 137 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | RepresentativeApplyState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | new HoldingCopyController | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 138 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 139 | Invoke | candidate | OverloadResolutionFailure |
| 139 | new RoutedEventArgs | unresolved | None |
| 140 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 140 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | view.FindName | unresolved | None |
| 141 | copy.RaiseEvent | unresolved | None |
| 141 | new RoutedEventArgs | unresolved | None |
| 141 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | copy.RaiseEvent | unresolved | None |
| 141 | new RoutedEventArgs | unresolved | None |
| 141 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | Test | candidate | OverloadResolutionFailure |
| 143 | fake.Complete | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Test | candidate | OverloadResolutionFailure |
| 143 | Field<int> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | host.Close | unresolved | None |
| 143 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RepresentativeApplyState() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HoldingCopyController(state) |
| 137 | local-declaration | 지역 변수를 선언합니다: var state=RepresentativeApplyState(); |
| 137 | local-declaration | 지역 변수를 선언합니다: var fake=new HoldingCopyController(state); |
| 137 | local-declaration | 지역 변수를 선언합니다: var confirmations=0; |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: state=RepresentativeApplyState() |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: fake=new HoldingCopyController(state) |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: confirmations=0 |
| 138 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 138 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>{confirmations++;return true;} |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return true;}} |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 138 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return true;}}; |
| 138 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 138 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>{confirmations++;return true;}} |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[0].Key],state.Points[0].Key)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[0].Key],state.Points[0].Key) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[1].Key],state.Points[1].Key)) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[1].Key],state.Points[1].Key) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CopyReferenceButton") |
| 140 | local-declaration | 지역 변수를 선언합니다: var copy=(Button)view.FindName("CopyReferenceButton"); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: copy=(Button)view.FindName("CopyReferenceButton") |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_write_pending_blocks_second_confirmation_and_second_dispatch",fake.Calls==1&&confirmations==1&&!copy.IsEnabled) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Complete() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("copy_write_completion_releases_ui_command_gate",copy.IsEnabled&&Field<int>(view,"_requests")==0) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<int>(view,"_requests") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_release` · L148–148

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Program.HoldingCopyController._release |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 148 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: _release=new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Snapshot` · L149–149

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.HoldingCopyController.Snapshot |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Snapshot` · L149–149

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.HoldingCopyController.Snapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Snapshot` · L149–149

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L149-L149)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.HoldingCopyController.Snapshot.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `Changed` · L150–150

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L150-L150)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Program.HoldingCopyController.Changed |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Calls` · L151–151

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L151-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.HoldingCopyController.Calls |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAsync` · L152–153

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:152–153](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L152-L153)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.HoldingCopyController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 153 | return | 호출자에게 값 또는 제어를 반환합니다: return _release.Task; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Complete` · L154–154

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L154-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.HoldingCopyController.Complete() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:16206:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 154 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 154 | _release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 154 | assignment | 값을 대상에 대입합니다: Snapshot=Snapshot with{Version=Snapshot.Version+1} |
| 154 | assignment | 값을 대상에 대입합니다: Version=Snapshot.Version+1 |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this,EventArgs.Empty) |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _release.TrySetResult() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunManualContextChecks` · L157–230

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:157–230](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L157-L230)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunManualContextChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 159 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | RepresentativeApplyState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 159 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 159 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 159 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 159 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | view.FindName | unresolved | None |
| 161 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 161 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 161 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | menu.Items.OfType<MenuItem>().Single | unresolved | None |
| 162 | menu.Items.OfType<MenuItem> | unresolved | None |
| 162 | .ToString | unresolved | None |
| 162 | .StartsWith | unresolved | None |
| 163 | menu.Items.OfType<MenuItem>().Single | unresolved | None |
| 163 | menu.Items.OfType<MenuItem> | unresolved | None |
| 163 | .ToString | unresolved | None |
| 163 | .StartsWith | unresolved | None |
| 164 | force.RaiseEvent | unresolved | None |
| 164 | new RoutedEventArgs | unresolved | None |
| 164 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | fake.Calls[0].Request.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 166 | fake.Calls[0].Request.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 167 | edit.RaiseEvent | unresolved | None |
| 167 | new RoutedEventArgs | unresolved | None |
| 167 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | fake.Calls[^1].Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 171 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 171 | state.Points.Select(point=>point.Key==other?manual:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 171 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 171 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 172 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | ((TextBlock)view.FindName("PointJudgesText")).Text.Contains | unresolved | None |
| 173 | view.FindName | unresolved | None |
| 174 | ((TextBlock)view.FindName("PointErrorText")).Text.Contains | unresolved | None |
| 174 | view.FindName | unresolved | None |
| 174 | fake.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 175 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().ToArray | resolved | object[] System.Collections.Generic.IEnumerable<object>.ToArray<object>() |
| 175 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 175 | view.FindName | unresolved | None |
| 176 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | view.FindName | unresolved | None |
| 178 | view.FindName | unresolved | None |
| 178 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | Render | candidate | OverloadResolutionFailure |
| 179 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 181 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 181 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 181 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 181 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 181 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | view.FindName | unresolved | None |
| 183 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | errorText.Contains | unresolved | None |
| 184 | errorText.Contains | unresolved | None |
| 184 | errorText.Contains | unresolved | None |
| 185 | Render | candidate | OverloadResolutionFailure |
| 186 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | view.FindName | unresolved | None |
| 187 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 190 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | ((TextBlock)view.FindName("PointErrorText")).Text.Contains | unresolved | None |
| 191 | view.FindName | unresolved | None |
| 195 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | pendingFinal.MeasurementStatusText.Contains | resolved | bool string.Contains(string) |
| 196 | incompleteFinals.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 197 | new Dictionary<string,CManualInspectionUiOffset> | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset>.Dictionary() |
| 197 | new | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 198 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 198 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 198 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 198 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 200 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count | resolved | int System.Collections.Generic.IEnumerable<object>.Count<object>() |
| 200 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 200 | view.FindName | unresolved | None |
| 201 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 201 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count | resolved | int System.Collections.Generic.IEnumerable<object>.Count<object>() |
| 201 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 201 | view.FindName | unresolved | None |
| 202 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count | resolved | int System.Collections.Generic.IEnumerable<object>.Count<object>() |
| 202 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 202 | view.FindName | unresolved | None |
| 203 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 204 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 205 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 206 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 206 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1605 |
| 207 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | menu.Items.OfType<MenuItem>().Single | unresolved | None |
| 207 | menu.Items.OfType<MenuItem> | unresolved | None |
| 207 | .ToString | unresolved | None |
| 207 | .StartsWith | unresolved | None |
| 207 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 207 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 208 | force.RaiseEvent | unresolved | None |
| 208 | new RoutedEventArgs | unresolved | None |
| 208 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 208 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | new Vector | unresolved | None |
| 212 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:343 |
| 212 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 212 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Invoke | candidate | OverloadResolutionFailure |
| 213 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | map.RestoreView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.RestoreView(double, Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:343 |
| 214 | new Vector | unresolved | None |
| 214 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | Invoke | candidate | OverloadResolutionFailure |
| 214 | new Point | unresolved | None |
| 214 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 217 | Invoke | candidate | OverloadResolutionFailure |
| 217 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 217 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 217 | Test | candidate | OverloadResolutionFailure |
| 218 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 218 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 218 | Invoke | candidate | OverloadResolutionFailure |
| 218 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 218 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 220 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Invoke | candidate | OverloadResolutionFailure |
| 220 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 222 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 222 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 222 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 222 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Invoke | candidate | OverloadResolutionFailure |
| 223 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 224 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | Invoke | candidate | OverloadResolutionFailure |
| 226 | Invoke | candidate | OverloadResolutionFailure |
| 226 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | Invoke | candidate | OverloadResolutionFailure |
| 227 | Centre | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 229 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 229 | host.Close | unresolved | None |
| 229 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 159 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 159 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>throw new InvalidOperationException("Manual OK is not a motion operation") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RepresentativeApplyState() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>throw new InvalidOperationException("Manual OK is not a motion operation")} |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Manual OK is not a motion operation") |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 159 | local-declaration | 지역 변수를 선언합니다: var state=RepresentativeApplyState(); |
| 159 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 159 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>throw new InvalidOperationException("Manual OK is not a motion operation")}; |
| 159 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 159 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Manual OK is not a motion operation") |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: state=RepresentativeApplyState() |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>throw new InvalidOperationException("Manual OK is not a motion operation")} |
| 159 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 160 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 160 | local-declaration | 지역 변수를 선언합니다: var key=state.Points[0].Key; |
| 160 | local-declaration | 지역 변수를 선언합니다: var other=state.Points[1].Key; |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: key=state.Points[0].Key |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: other=state.Points[1].Key |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([key,other],key)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([key,other],key) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("측정 완료",StringComparison.Ordinal)==true) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .StartsWith("측정 완료",StringComparison.Ordinal) |
| 162 | local-declaration | 지역 변수를 선언합니다: var menu=map.ContextMenu!; |
| 162 | local-declaration | 지역 변수를 선언합니다: var force=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("측정 완료",StringComparison.Ordinal)==true); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: menu=map.ContextMenu! |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: force=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("측정 완료",StringComparison.Ordinal)==true) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("편차 직접 입력",StringComparison.Ordinal)==true) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .StartsWith("편차 직접 입력",StringComparison.Ordinal) |
| 163 | local-declaration | 지역 변수를 선언합니다: var edit=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("편차 직접 입력",StringComparison.Ordinal)==true); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: edit=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("편차 직접 입력",StringComparison.Ordinal)==true) |
| 164 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: force.RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_force_ok_dispatches_selected_keys_without_motion_or_implicit_save",fake.Calls.Count==1&&fake.Calls[0].Action==EN_MANUAL_INSPECTION_UI_ACTION.ForceMeasurement &&fake.Calls[0].Request.Keys.ToHashSet().SetEqua… |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.Keys.ToHashSet().SetEquals([key,other]) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[0].Request.Keys.ToHashSet() |
| 167 | assignment | 값을 대상에 대입합니다: view.NumericInputForTesting=(_,_)=>{numeric++;return numeric%2==1?"4":"-6";} |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: edit.RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 167 | conditional-expression | 조건에 따라 결과식을 선택합니다: numeric%2==1?"4":"-6" |
| 167 | local-declaration | 지역 변수를 선언합니다: var numeric=0; |
| 167 | return | 호출자에게 값 또는 제어를 반환합니다: return numeric%2==1?"4":"-6"; |
| 167 | variable-initializer | 변수의 초기값을 지정합니다: numeric=0 |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_direct_input_edits_focus_only_and_passes_explicit_pair",numeric==2&&fake.Calls.Count==2&&fake.Calls[^1].Request.Keys.SequenceEqual([key])&&fake.Calls[^1].Request.ForcedXUm==4&&fake.Calls[^1].Request.ForcedY… |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls[^1].Request.Keys.SequenceEqual([key]) |
| 169 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 169 | assignment | 값을 대상에 대입합니다: IsOperatorResult=true |
| 169 | assignment | 값을 대상에 대입합니다: OperatorReason="사용자 우클릭 확정" |
| 169 | assignment | 값을 대상에 대입합니다: Source="OPERATOR" |
| 169 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 169 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 169 | assignment | 값을 대상에 대입합니다: CandidateXUm=null |
| 169 | assignment | 값을 대상에 대입합니다: CandidateYUm=null |
| 169 | local-declaration | 지역 변수를 선언합니다: var originalNg=state.Points[1]; |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: originalNg=state.Points[1] |
| 169 | local-declaration | 지역 변수를 선언합니다: var manual=originalNg with{WorkingJudge="OK",IsOperatorResult=true,OperatorReason="사용자 우클릭 확정",Source="OPERATOR",IsMeasurementOffsetInitialized=false,IsMeasurementStateCleared=false,CandidateXUm=null,CandidateYUm=null, DisplayedMe |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: manual=originalNg with{WorkingJudge="OK",IsOperatorResult=true,OperatorReason="사용자 우클릭 확정",Source="OPERATOR",IsMeasurementOffsetInitialized=false,IsMeasurementStateCleared=false,CandidateXUm=null,CandidateYUm=null, DisplayedMeasur |
| 170 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin="사용자 수동 확정 · 원측정 NG 보존" |
| 171 | assignment | 값을 대상에 대입합니다: Version=506 |
| 171 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select(point=>point.Key==other?manual:point).ToArray() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=506,Points=state.Points.Select(point=>point.Key==other?manual:point).ToArray()}) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point.Key==other?manual:point).ToArray() |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point.Key==other?manual:point) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 171 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.Key==other?manual:point |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([other],other)) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([other],other) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointJudgesText")).Text.Contains("수동") |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointJudgesText") |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("manual_ok_reply_is_labeled_operator_while_original_ng_stays_preserved",((TextBlock)view.FindName("PointJudgesText")).Text.Contains("수동") &&!((TextBlock)view.FindName("PointErrorText")).Text.Contains("실측")&&fake.Sna… |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointErrorText")).Text.Contains("실측") |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointErrorText") |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Single(point=>point.Key==other) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"SourceFilter","OPERATOR") |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().ToArray() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 175 | local-declaration | 지역 변수를 선언합니다: var rows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().ToArray(); |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: rows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().ToArray() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("manual_ok_source_filter_lists_operator_result_without_promoting_raw",rows.Length==1&&manual.MeasurementSourceCode=="OPERATOR"&&manual.OriginalXUm==originalNg.OriginalXUm) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("manual_ok_working_reply_does_not_change_saved_csv_identity",fake.Snapshot.FinalOffsetFilePath==state.FinalOffsetFilePath&&fake.Snapshot.FinalOffsetRevisionId==state.FinalOffsetRevisionId) |
| 178 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("InspectorSection")).IsExpanded=true |
| 178 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("RightPaneTabs")).SelectedIndex=0 |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("InspectorSection") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("RightPaneTabs") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"manual-ok-"+theme.ToLowerInvariant()+".png") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 179 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 180 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 180 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 180 | assignment | 값을 대상에 대입합니다: BaseXUm=7 |
| 180 | assignment | 값을 대상에 대입합니다: BaseYUm=-9 |
| 180 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=0 |
| 180 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=0 |
| 180 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="OPERATOR_FINAL" |
| 180 | local-declaration | 지역 변수를 선언합니다: var finalOnly=manual with{WorkingXUm=null,WorkingYUm=null,BaseXUm=7,BaseYUm=-9,ReferenceFinalXUm=0,ReferenceFinalYUm=0,ReferenceValueKind="OPERATOR_FINAL"}; |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: finalOnly=manual with{WorkingXUm=null,WorkingYUm=null,BaseXUm=7,BaseYUm=-9,ReferenceFinalXUm=0,ReferenceFinalYUm=0,ReferenceValueKind="OPERATOR_FINAL"} |
| 181 | assignment | 값을 대상에 대입합니다: Version=507 |
| 181 | assignment | 값을 대상에 대입합니다: Points=[finalOnly] |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=507,Points=[finalOnly]}) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([other],other)) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([other],other) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointErrorText") |
| 182 | local-declaration | 지역 변수를 선언합니다: var errorText=((TextBlock)view.FindName("PointErrorText")).Text; |
| 182 | variable-initializer | 변수의 초기값을 지정합니다: errorText=((TextBlock)view.FindName("PointErrorText")).Text |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("operator_final_only_never_invents_base_or_zero_as_residual",!finalOnly.UsesAppliedMeasurement&&finalOnly.MeasurementXUm is null&&finalOnly.MeasurementYUm is null &&errorText.Contains("유효 측정 편차 없음")&&!errorText.Cont… |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errorText.Contains("유효 측정 편차 없음") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errorText.Contains("실측") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: errorText.Contains("L1") |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"manual-final-only-light.png") |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 186 | local-declaration | 지역 변수를 선언합니다: var plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 186 | local-declaration | 지역 변수를 선언합니다: var residualCount=plot.Metrics.Count; |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: residualCount=plot.Metrics.Count |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("operator_final_only_is_not_fabricated_as_working_measurement",residualCount==0&&plot.Metrics.Count==0) |
| 189 | assignment | 값을 대상에 대입합니다: BaseXUm=3 |
| 189 | assignment | 값을 대상에 대입합니다: BaseYUm=-2 |
| 189 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 189 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-8 |
| 189 | local-declaration | 지역 변수를 선언합니다: var capturedFinal=finalOnly with{BaseXUm=3,BaseYUm=-2,ReferenceFinalXUm=12,ReferenceFinalYUm=-8}; |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: capturedFinal=finalOnly with{BaseXUm=3,BaseYUm=-2,ReferenceFinalXUm=12,ReferenceFinalYUm=-8} |
| 190 | assignment | 값을 대상에 대입합니다: Version=508 |
| 190 | assignment | 값을 대상에 대입합니다: Points=[capturedFinal] |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=508,Points=[capturedFinal]}) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("operator_old_final_without_current_deviation_is_not_new_measurement",((TextBlock)view.FindName("PointErrorText")).Text.Contains("유효 측정 편차 없음")&&capturedFinal.MeasurementXUm is null&&capturedFinal.MeasurementYUm is … |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointErrorText")).Text.Contains("유효 측정 편차 없음") |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointErrorText") |
| 192 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 192 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="" |
| 192 | local-declaration | 지역 변수를 선언합니다: var pendingFinal=capturedFinal with{HasAppliedOffset=false,ReferenceValueUnavailableReason=""}; |
| 192 | variable-initializer | 변수의 초기값을 지정합니다: pendingFinal=capturedFinal with{HasAppliedOffset=false,ReferenceValueUnavailableReason=""} |
| 193 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 193 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=double.NaN |
| 193 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="출처 미확인" |
| 193 | local-declaration | 지역 변수를 선언합니다: var incompleteFinals=new[]{pendingFinal with{ReferenceFinalYUm=null},pendingFinal with{ReferenceFinalXUm=double.NaN},pendingFinal with{ReferenceValueUnavailableReason="출처 미확인"}, pendingFinal with{IsMasked=true},pendingFinal with{I |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: incompleteFinals=new[]{pendingFinal with{ReferenceFinalYUm=null},pendingFinal with{ReferenceFinalXUm=double.NaN},pendingFinal with{ReferenceValueUnavailableReason="출처 미확인"}, pendingFinal with{IsMasked=true},pendingFinal with{IsMea |
| 194 | assignment | 값을 대상에 대입합니다: IsMasked=true |
| 194 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 194 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=true |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pendingFinal.MeasurementStatusText.Contains("미측정") |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("pending_operator_final_is_completed_history_without_fabricated_residual",!pendingFinal.HasMeasurementHistory&&pendingFinal.MeasurementStatusText.Contains("미측정") &&pendingFinal.MeasurementXUm is null&&pendingFinal.M… |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: incompleteFinals.All(point=>!point.HasMeasurementHistory) |
| 197 | assignment | 값을 대상에 대입합니다: Version=509 |
| 197 | assignment | 값을 대상에 대입합니다: Points=[pendingFinal] |
| 197 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{other,new(0,0)}} |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,CManualInspectionUiOffset>{{other,new(0,0)}} |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0,0) |
| 197 | local-declaration | 지역 변수를 선언합니다: var pendingState=state with{Version=509,Points=[pendingFinal],FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{other,new(0,0)}}, FinalAppliedPointKeys=new HashSet<string>(),FinalInitializedPointKeys=new HashSet< |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: pendingState=state with{Version=509,Points=[pendingFinal],FinalOffsetPoints=new Dictionary<string,CManualInspectionUiOffset>{{other,new(0,0)}}, FinalAppliedPointKeys=new HashSet<string>(),FinalInitializedPointKeys=new HashSet<stri |
| 198 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=new HashSet<string>() |
| 198 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=new HashSet<string>{other} |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{other} |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(pendingState) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","MEASURED") |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 200 | local-declaration | 지역 변수를 선언합니다: var measuredRows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count(); |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: measuredRows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","OK") |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 201 | local-declaration | 지역 변수를 선언합니다: var okRows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count(); |
| 201 | variable-initializer | 변수의 초기값을 지정합니다: okRows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","UNMEASURED") |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 202 | local-declaration | 지역 변수를 선언합니다: var unmeasuredRows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count(); |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: unmeasuredRows=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","ALL") |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 203 | local-declaration | 지역 변수를 선언합니다: var unknownResidualCount=plot.Metrics.Count; |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: unknownResidualCount=plot.Metrics.Count |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("pending_operator_final_filters_are_consistent_and_both_unsaved_scatter_populations_stay_empty",measuredRows==0&&okRows==0&&unmeasuredRows==1&&unknownResidualCount==0&&plot.Metrics.Count==0) |
| 206 | assignment | 값을 대상에 대입합니다: Version=509 |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"SourceFilter","ALL") |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=509}) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([key,other],key)) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([key,other],key) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 207 | assignment | 값을 대상에 대입합니다: menu=map.ContextMenu! |
| 207 | assignment | 값을 대상에 대입합니다: force=menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("측정 완료",StringComparison.Ordinal)==true) |
| 207 | assignment | 값을 대상에 대입합니다: Version=510 |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(item=>item.Header?.ToString()?.StartsWith("측정 완료",StringComparison.Ordinal)==true) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .StartsWith("측정 완료",StringComparison.Ordinal) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=510}) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 207 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 208 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: force.RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_force_opened_before_source_change_does_not_dispatch",fake.Calls.Count==before) |
| 209 | assignment | 값을 대상에 대입합니다: view.NumericInputForTesting=(_,_)=>null |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(map.ActualWidth/2-(focusRect.Left+focusRect.Width/2)*1.8,map.ActualHeight/2-(focusRect.Top+focusRect.Height/2)*1.8) |
| 211 | local-declaration | 지역 변수를 선언합니다: var focusRect=Slots(map)[key]; |
| 211 | local-declaration | 지역 변수를 선언합니다: var inputPan=new Vector(map.ActualWidth/2-(focusRect.Left+focusRect.Width/2)*1.8,map.ActualHeight/2-(focusRect.Top+focusRect.Height/2)*1.8); |
| 211 | variable-initializer | 변수의 초기값을 지정합니다: focusRect=Slots(map)[key] |
| 211 | variable-initializer | 변수의 초기값을 지정합니다: inputPan=new Vector(map.ActualWidth/2-(focusRect.Left+focusRect.Width/2)*1.8,map.ActualHeight/2-(focusRect.Top+focusRect.Height/2)*1.8) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(1.8,inputPan) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre() |
| 212 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: map.ValueInputRequested+=(_,_)=>requests++ |
| 212 | local-declaration | 지역 변수를 선언합니다: var at=Centre(); |
| 212 | local-declaration | 지역 변수를 선언합니다: var requests=0; |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: at=Centre() |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: requests=0 |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",at,ModifierKeys.None,2) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("point_double_click_opens_numeric_input_instead_of_fitting_or_executing",requests==1&&map.Zoom==1.8&&map.Pan==inputPan&&fake.Calls.Count==before) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.RestoreView(1.7,new Vector(9,-4)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(9,-4) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",new Point(2,2),ModifierKeys.None,2) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(2,2) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("blank_double_click_retains_fit_without_manual_or_device_action",requests==1&&map.Zoom==1&&map.Pan==default&&fake.Calls.Count==before) |
| 216 | foreach | 컬렉션 요소를 순회합니다: foreach (var modifiers in new[]{ModifierKeys.Control,ModifierKeys.Alt}) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",Centre(),modifiers,2) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("modified_double_click_does_not_open_numeric_editor_"+modifiers,requests==count) |
| 217 | local-declaration | 지역 변수를 선언합니다: var count=requests; |
| 217 | variable-initializer | 변수의 초기값을 지정합니다: count=requests |
| 218 | assignment | 값을 대상에 대입합니다: Version=511 |
| 218 | assignment | 값을 대상에 대입합니다: IsBusy=true |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=511,IsBusy=true}) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",Centre(),ModifierKeys.None,2) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre() |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 218 | local-declaration | 지역 변수를 선언합니다: var blocked=requests; |
| 218 | variable-initializer | 변수의 초기값을 지정합니다: blocked=requests |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("busy_point_double_click_cannot_open_another_editor",requests==blocked&&fake.Calls.Count==before) |
| 220 | assignment | 값을 대상에 대입합니다: Version=512 |
| 220 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=512,IsOffsetEditPending=true}) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",Centre(),ModifierKeys.None,2) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("pending_offset_edit_point_double_click_is_blocked",requests==blocked&&fake.Calls.Count==before) |
| 222 | assignment | 값을 대상에 대입합니다: Version=513 |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=513}) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",0) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",Centre(),ModifierKeys.None,2) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre() |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 223 | local-declaration | 지역 변수를 선언합니다: var countBeforeOverview=requests; |
| 223 | variable-initializer | 변수의 초기값을 지정합니다: countBeforeOverview=requests |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_double_click_keeps_fit_without_numeric_input",requests==countBeforeOverview&&map.Zoom==1) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre() |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",first,ModifierKeys.None,1) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"CompletePointerGesture",first) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 226 | local-declaration | 지역 변수를 선언합니다: var first=Centre(); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: first=Centre() |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(map,"BeginPointerGesture",Centre(),ModifierKeys.None,2) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Centre() |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 227 | local-declaration | 지역 변수를 선언합니다: var afterNavigation=requests; |
| 227 | variable-initializer | 변수의 초기값을 지정합니다: afterNavigation=requests |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("overview_first_release_then_second_down_does_not_accidentally_edit",requests==afterNavigation&&fake.Calls.Count==before) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{manualContextCalls=fake.Calls.Count,numericRequests=requests}) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunManualContextChecks"]
 N0["L179 foreach"]
 M -->|포함| N0
 N1["L216 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Centre` · L210–210

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L210-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Centre() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Point |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 210 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 210 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point((rect.Left+rect.Width/2)*map.Zoom+map.Pan.X,(rect.Top+rect.Height/2)*map.Zoom+map.Pan.Y) |
| 210 | local-declaration | 지역 변수를 선언합니다: var rect=Slots(map)[key]; |
| 210 | return | 호출자에게 값 또는 제어를 반환합니다: return new Point((rect.Left+rect.Width/2)*map.Zoom+map.Pan.X,(rect.Top+rect.Height/2)*map.Zoom+map.Pan.Y); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: rect=Slots(map)[key] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunRealNumericKeypadChecks` · L232–255

[tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:232–255](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L232-L255)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunRealNumericKeypadChecks(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:299:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 234 | File.ReadAllText | unresolved | None |
| 234 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 234 | Path.Combine | resolved | string System.IO.Path.Combine(params System.ReadOnlySpan<string>) |
| 235 | text.IndexOf | unresolved | None |
| 235 | text.IndexOf | unresolved | None |
| 236 | text.IndexOf | unresolved | None |
| 236 | enumBody.Split(',').Select(name=>name.Trim()).Where(name=>name.Length>0).ToArray | unresolved | None |
| 236 | enumBody.Split(',').Select(name=>name.Trim()).Where | unresolved | None |
| 236 | enumBody.Split(',').Select | unresolved | None |
| 236 | enumBody.Split | unresolved | None |
| 236 | name.Trim | unresolved | None |
| 237 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 237 | Enum.GetNames<EN_RECIPE_DATA_TYPE>().SequenceEqual | candidate | OverloadResolutionFailure |
| 237 | Enum.GetNames<EN_RECIPE_DATA_TYPE> | resolved | string[] System.Enum.GetNames<Drilling.Common.Managers.EN_RECIPE_DATA_TYPE>() |
| 240 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 240 | new CValueInputDialog | candidate | OverloadResolutionFailure |
| 244 | dialog.FindName | unresolved | None |
| 244 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 245 | Render | candidate | OverloadResolutionFailure |
| 245 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 246 | ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single | unresolved | None |
| 246 | ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button> | unresolved | None |
| 246 | ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single | unresolved | None |
| 246 | ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid> | unresolved | None |
| 246 | .ToString | unresolved | None |
| 247 | ok.RaiseEvent | unresolved | None |
| 247 | new RoutedEventArgs | unresolved | None |
| 249 | dialog.ShowDialog | unresolved | None |
| 249 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 250 | new CValueInputDialog | candidate | OverloadResolutionFailure |
| 252 | ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single | unresolved | None |
| 252 | ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button> | unresolved | None |
| 252 | ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single | unresolved | None |
| 252 | ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid> | unresolved | None |
| 252 | .ToString | unresolved | None |
| 252 | button.RaiseEvent | unresolved | None |
| 252 | new RoutedEventArgs | unresolved | None |
| 253 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 253 | cancelled.ShowDialog | unresolved | None |
| 253 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 253 | typeof(CValueInputDialog).Assembly.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(Path.GetFullPath(Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs"))) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs")) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs") |
| 234 | local-declaration | 지역 변수를 선언합니다: var text=File.ReadAllText(Path.GetFullPath(Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs"))); |
| 234 | variable-initializer | 변수의 초기값을 지정합니다: text=File.ReadAllText(Path.GetFullPath(Path.Combine(_uiSource,"..","Drilling.Common","Managers","CRecipeManager.cs"))) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.IndexOf("public enum EN_RECIPE_DATA_TYPE",StringComparison.Ordinal) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.IndexOf('}',start) |
| 235 | local-declaration | 지역 변수를 선언합니다: var start=text.IndexOf("public enum EN_RECIPE_DATA_TYPE",StringComparison.Ordinal); |
| 235 | local-declaration | 지역 변수를 선언합니다: var end=text.IndexOf('}',start); |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: start=text.IndexOf("public enum EN_RECIPE_DATA_TYPE",StringComparison.Ordinal) |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: end=text.IndexOf('}',start) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.IndexOf('{',start) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: enumBody.Split(',').Select(name=>name.Trim()).Where(name=>name.Length>0).ToArray() |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: enumBody.Split(',').Select(name=>name.Trim()).Where(name=>name.Length>0) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: enumBody.Split(',').Select(name=>name.Trim()) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: enumBody.Split(',') |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.Trim() |
| 236 | local-declaration | 지역 변수를 선언합니다: var enumBody=text[(text.IndexOf('{',start)+1)..end]; |
| 236 | local-declaration | 지역 변수를 선언합니다: var actualNames=enumBody.Split(',').Select(name=>name.Trim()).Where(name=>name.Length>0).ToArray(); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: enumBody=text[(text.IndexOf('{',start)+1)..end] |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: actualNames=enumBody.Split(',').Select(name=>name.Trim()).Where(name=>name.Length>0).ToArray() |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("keypad_uses_exact_production_recipe_data_type_enum",Enum.GetNames<EN_RECIPE_DATA_TYPE>().SequenceEqual(actualNames)) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.GetNames<EN_RECIPE_DATA_TYPE>().SequenceEqual(actualNames) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enum.GetNames<EN_RECIPE_DATA_TYPE>() |
| 238 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CValueInputDialog("X 편차 · µm · 실제 키패드 검증","",EN_RECIPE_DATA_TYPE.Double,-1000,1000) {Left=-20000,Top=-20000,WindowStartupLocation=WindowStartupLocation.Manual,ShowInTaskbar=false,ShowActivated=false} |
| 240 | local-declaration | 지역 변수를 선언합니다: var dialog=new CValueInputDialog("X 편차 · µm · 실제 키패드 검증","",EN_RECIPE_DATA_TYPE.Double,-1000,1000) {Left=-20000,Top=-20000,WindowStartupLocation=WindowStartupLocation.Manual,ShowInTaskbar=false,ShowActivated=false}; |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: dialog=new CValueInputDialog("X 편차 · µm · 실제 키패드 검증","",EN_RECIPE_DATA_TYPE.Double,-1000,1000) {Left=-20000,Top=-20000,WindowStartupLocation=WindowStartupLocation.Manual,ShowInTaskbar=false,ShowActivated=false} |
| 241 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 241 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 241 | assignment | 값을 대상에 대입합니다: WindowStartupLocation=WindowStartupLocation.Manual |
| 241 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 241 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 242 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: dialog.Loaded+=(_,_)=> { var box=(TextBox)dialog.FindName("ValueTextBox");Test("real_keypad_missing_initial_value_stays_blank_"+theme,box.Text=="");box.Text="-12.5"; Render(dialog,"manual-keypad-"+theme.ToLowerInvariant()+".png"); |
| 244 | assignment | 값을 대상에 대입합니다: box.Text="-12.5" |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.FindName("ValueTextBox") |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("real_keypad_missing_initial_value_stays_blank_"+theme,box.Text=="") |
| 244 | local-declaration | 지역 변수를 선언합니다: var box=(TextBox)dialog.FindName("ValueTextBox"); |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: box=(TextBox)dialog.FindName("ValueTextBox") |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(dialog,"manual-keypad-"+theme.ToLowerInvariant()+".png") |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single(button=>button.Content?.ToString()=="OK") |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>() |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 246 | local-declaration | 지역 변수를 선언합니다: var ok=((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single(button=>button.Content?.ToString()=="OK"); |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: ok=((Grid)((Border)dialog.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single(button=>button.Content?.ToString()=="OK") |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ok.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("real_keypad_accepts_signed_decimal_with_existing_ui_"+theme,accepted==true&&dialog.ResultValue=="-12.5") |
| 249 | local-declaration | 지역 변수를 선언합니다: var accepted=dialog.ShowDialog(); |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: accepted=dialog.ShowDialog() |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CValueInputDialog("Y 편차 · µm","",EN_RECIPE_DATA_TYPE.Double,-1000,1000) {Left=-20000,Top=-20000,WindowStartupLocation=WindowStartupLocation.Manual,ShowInTaskbar=false,ShowActivated=false} |
| 250 | local-declaration | 지역 변수를 선언합니다: var cancelled=new CValueInputDialog("Y 편차 · µm","",EN_RECIPE_DATA_TYPE.Double,-1000,1000) {Left=-20000,Top=-20000,WindowStartupLocation=WindowStartupLocation.Manual,ShowInTaskbar=false,ShowActivated=false}; |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: cancelled=new CValueInputDialog("Y 편차 · µm","",EN_RECIPE_DATA_TYPE.Double,-1000,1000) {Left=-20000,Top=-20000,WindowStartupLocation=WindowStartupLocation.Manual,ShowInTaskbar=false,ShowActivated=false} |
| 251 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 251 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 251 | assignment | 값을 대상에 대입합니다: WindowStartupLocation=WindowStartupLocation.Manual |
| 251 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 251 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single(item=>item.Content?.ToString()=="CANCEL") |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: button.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 252 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: cancelled.Loaded+=(_,_)=>{var button=((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single(item=>item.Content?.ToString()=="CANCEL");button.RaiseEvent(new RoutedEventArgs(Butto |
| 252 | local-declaration | 지역 변수를 선언합니다: var button=((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single(item=>item.Content?.ToString()=="CANCEL"); |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: button=((Grid)((Border)cancelled.Content).Child).Children.OfType<Grid>().Single().Children.OfType<Button>().Single(item=>item.Content?.ToString()=="CANCEL") |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("real_keypad_cancel_keeps_missing_value_empty_"+theme,cancelled.ShowDialog()==false&&cancelled.ResultValue=="") |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancelled.ShowDialog() |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{theme,keypadAssembly=typeof(CValueInputDialog).Assembly.GetName().Name}) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CValueInputDialog).Assembly.GetName() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRealNumericKeypadChecks"]
 N0["L238 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
