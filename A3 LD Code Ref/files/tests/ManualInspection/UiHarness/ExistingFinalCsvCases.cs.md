# tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 8f89d10564765ab9d2ab03dbb4e62275aedb27e97baa84b5d714959b3cfd0b11 |
| 파일 분류 | code |
| 원본 크기/행 | 9,509 bytes / 110 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/495c4e7c435d68ba2ed2.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–110 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ExistingFinalCsv | MethodDeclaration | L12–23 | int Program.ExistingFinalCsv() |
| SelectMeasurementView | MethodDeclaration | L27–30 | void Program.SelectMeasurementView(Drilling.UI.Views.CManualInspectionView) |
| SelectViewChoice | MethodDeclaration | L32–37 | void Program.SelectViewChoice(Drilling.UI.Views.CManualInspectionView, string, string) |
| ExistingCsvState | MethodDeclaration | L39–62 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.ExistingCsvState() |
| RunExistingFinalCsvBehavior | MethodDeclaration | L64–92 | void Program.RunExistingFinalCsvBehavior(System.Collections.Generic.List<object>) |
| RunExistingFinalCsvLayouts | MethodDeclaration | L94–107 | void Program.RunExistingFinalCsvLayouts(System.Collections.Generic.List<object>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `ExistingFinalCsv` · L12–23

[tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:12–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L12-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ExistingFinalCsv() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:219:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 15 | RunExistingFinalCsvBehavior | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | RunExistingFinalCsvLayouts | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 18 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 18 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 18 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 18 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 18 | File.ReadAllBytes | unresolved | None |
| 18 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 21 | File.WriteAllText | unresolved | None |
| 21 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 21 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 21 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 22 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 14 | local-declaration | 지역 변수를 선언합니다: var observations=new List<object>(); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: observations=new List<object>() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunExistingFinalCsvBehavior(observations) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunExistingFinalCsvLayouts(observations) |
| 15 | try | 예외 처리 범위입니다: try |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_unexpected_exception",false,error.ToString()) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 16 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 17 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"}; |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"} |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file))) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,file)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,file) |
| 18 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 19 | local-declaration | 지역 변수를 선언합니다: var report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual source-linked WPF control constructed directly, default selections and existing saved CSV metad |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual source-linked WPF control constructed directly, default selections and existing saved CSV metadata; |
| 21 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-existing-final-csv-results.json"),JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true})) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-existing-final-csv-results.json") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true}) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Existing final CSV UI: {Checks.Count-_failures}/{Checks.Count}") |
| 22 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExistingFinalCsv"]
 N0["L15 try"]
 M -->|포함| N0
 N1["L16 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectMeasurementView` · L27–30

[tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:27–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L27-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SelectMeasurementView(Drilling.UI.Views.CManualInspectionView) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | Drilling.UI.Views.CManualInspectionView | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 29 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SelectViewChoice` · L32–37

[tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:32–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L32-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SelectViewChoice(Drilling.UI.Views.CManualInspectionView, string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | Drilling.UI.Views.CManualInspectionView | None | False /  |
| name | string | None | False /  |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | view.FindName | unresolved | None |
| 35 | combo.Items.Cast<object>().Single | unresolved | None |
| 35 | combo.Items.Cast<object> | unresolved | None |
| 35 | item.GetType().GetProperty("Value")!.GetValue | unresolved | None |
| 35 | item.GetType().GetProperty | unresolved | None |
| 35 | item.GetType | unresolved | None |
| 35 | .ToString | unresolved | None |
| 36 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 34 | local-declaration | 지역 변수를 선언합니다: var combo=(ComboBox)view.FindName(name); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: combo=(ComboBox)view.FindName(name) |
| 35 | assignment | 값을 대상에 대입합니다: combo.SelectedItem=combo.Items.Cast<object>().Single(item=>item.GetType().GetProperty("Value")!.GetValue(item)?.ToString()==value) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: combo.Items.Cast<object>().Single(item=>item.GetType().GetProperty("Value")!.GetValue(item)?.ToString()==value) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: combo.Items.Cast<object>() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Value")!.GetValue(item) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Value") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExistingCsvState` · L39–62

[tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:39–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L39-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.ExistingCsvState() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:219:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 41 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | picked.Select((index,i)=>seed.Points[index] with { Source="MEASURED",IsProxy=false,ReferenceKey="",IsMasked=i==7,WorkingJudge=i==1?"NG":"OK", WorkingXUm=.2+i*.1,WorkingYUm=-.3-i*.1,OriginalJudge=i==1?"NG":"OK",OriginalXUm=.2+i*.1,OriginalYUm=-.3-i*.1, HasAppliedOffset=true,BaseXUm=900+i,BaseYUm=-800-i,CandidateXUm=1200+i,CandidateYUm=-1100-i, IsMea… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 42 | picked.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<int, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 53 | points.Select((point,i)=>(point.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))) .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> System.Collections.Generic.IEnumerable<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)>.ToDictionary<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value), string, Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value), string>, System.Func<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value), Drilling.UI.Views.CManualInspectionUiOffset>, System.Collections.Generic.IEqualityComparer<string>?) |
| 53 | points.Select | resolved | System.Collections.Generic.IEnumerable<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, (string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)>) |
| 53 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 55 | points.Where((_,i)=>i!=4).Select(point=>point.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 55 | points.Where((_,i)=>i!=4).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 55 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, bool>) |
| 56 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 58 | new string | resolved | string.String(char, int) |
| 59 | new DateTimeOffset | resolved | System.DateTimeOffset.DateTimeOffset(int, int, int, int, int, int, System.TimeSpan) |
| 59 | TimeSpan.FromHours | resolved | System.TimeSpan System.TimeSpan.FromHours(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(160) |
| 41 | local-declaration | 지역 변수를 선언합니다: var seed=Snapshot(160); |
| 41 | local-declaration | 지역 변수를 선언합니다: var picked=new[]{1,2,3,4,5,80,81,82}; |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: seed=Snapshot(160) |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: picked=new[]{1,2,3,4,5,80,81,82} |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: picked.Select((index,i)=>seed.Points[index] with { Source="MEASURED",IsProxy=false,ReferenceKey="",IsMasked=i==7,WorkingJudge=i==1?"NG":"OK", WorkingXUm=.2+i*.1,WorkingYUm=-.3-i*.1,OriginalJudge=i==1?"NG":"OK",OriginalXU… |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: picked.Select((index,i)=>seed.Points[index] with { Source="MEASURED",IsProxy=false,ReferenceKey="",IsMasked=i==7,WorkingJudge=i==1?"NG":"OK", WorkingXUm=.2+i*.1,WorkingYUm=-.3-i*.1,OriginalJudge=i==1?"NG":"OK",OriginalXU… |
| 42 | local-declaration | 지역 변수를 선언합니다: var points=picked.Select((index,i)=>seed.Points[index] with { Source="MEASURED",IsProxy=false,ReferenceKey="",IsMasked=i==7,WorkingJudge=i==1?"NG":"OK", WorkingXUm=.2+i*.1,WorkingYUm=-.3-i*.1,OriginalJudge=i==1?"NG":"OK",OriginalX |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: points=picked.Select((index,i)=>seed.Points[index] with { Source="MEASURED",IsProxy=false,ReferenceKey="",IsMasked=i==7,WorkingJudge=i==1?"NG":"OK", WorkingXUm=.2+i*.1,WorkingYUm=-.3-i*.1,OriginalJudge=i==1?"NG":"OK",OriginalXUm=. |
| 44 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 44 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 44 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 44 | assignment | 값을 대상에 대입합니다: IsMasked=i==7 |
| 44 | assignment | 값을 대상에 대입합니다: WorkingJudge=i==1?"NG":"OK" |
| 44 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1?"NG":"OK" |
| 45 | assignment | 값을 대상에 대입합니다: WorkingXUm=.2+i*.1 |
| 45 | assignment | 값을 대상에 대입합니다: WorkingYUm=-.3-i*.1 |
| 45 | assignment | 값을 대상에 대입합니다: OriginalJudge=i==1?"NG":"OK" |
| 45 | assignment | 값을 대상에 대입합니다: OriginalXUm=.2+i*.1 |
| 45 | assignment | 값을 대상에 대입합니다: OriginalYUm=-.3-i*.1 |
| 45 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1?"NG":"OK" |
| 46 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 46 | assignment | 값을 대상에 대입합니다: BaseXUm=900+i |
| 46 | assignment | 값을 대상에 대입합니다: BaseYUm=-800-i |
| 46 | assignment | 값을 대상에 대입합니다: CandidateXUm=1200+i |
| 46 | assignment | 값을 대상에 대입합니다: CandidateYUm=-1100-i |
| 47 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 47 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=false |
| 49 | local-declaration | 지역 변수를 선언합니다: double[] xs=[10,2,20,0,0,-4,4,7],ys=[-5,3,7,0,0,6,2,-8]; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: xs=[10,2,20,0,0,-4,4,7] |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: ys=[-5,3,7,0,0,6,2,-8] |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return seed with { Version=400,RecipeId="test0929",RunId="NATIVE-SYNTHETIC-RUN",CoordinateSignature="EXISTING-CSV-COORD",Points=points, HasFinalOffsetSnapshot=true,FinalOffsetPoints=points.Select((point,i)=>(point.Key,Value:new CM |
| 52 | assignment | 값을 대상에 대입합니다: Version=400 |
| 52 | assignment | 값을 대상에 대입합니다: RecipeId="test0929" |
| 52 | assignment | 값을 대상에 대입합니다: RunId="NATIVE-SYNTHETIC-RUN" |
| 52 | assignment | 값을 대상에 대입합니다: CoordinateSignature="EXISTING-CSV-COORD" |
| 52 | assignment | 값을 대상에 대입합니다: Points=points |
| 53 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=true |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,i)=>(point.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(xs[i],ys[i]) |
| 53 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=points.Select((point,i)=>(point.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))) .ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((point,i)=>(point.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))) .ToDictionary(pair=>pair.Key,pair=>pair.Value,StringComparer.Ordinal) |
| 55 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=points.Where((_,i)=>i!=4).Select(point=>point.Key).ToHashSet(StringComparer.Ordinal) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where((_,i)=>i!=4).Select(point=>point.Key).ToHashSet(StringComparer.Ordinal) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where((_,i)=>i!=4).Select(point=>point.Key) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where((_,i)=>i!=4) |
| 56 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=new HashSet<string>([points[4].Key],StringComparer.Ordinal) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>([points[4].Key],StringComparer.Ordinal) |
| 57 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath=@"C:\SyntheticOnly\Config\RECIPE\test0929_reviewoffset\20261124_171100_001_reviewoffset.csv" |
| 58 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="20261124_171100_001_reviewoffset.csv" |
| 58 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256=new string('c',64) |
| 58 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId="EXISTING-CSV-A" |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('c',64) |
| 59 | assignment | 값을 대상에 대입합니다: FinalOffsetSavedAt=new DateTimeOffset(2026,11,24,17,11,0,TimeSpan.FromHours(9)) |
| 59 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount=7 |
| 59 | assignment | 값을 대상에 대입합니다: FinalOffsetInitializedRowCount=1 |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DateTimeOffset(2026,11,24,17,11,0,TimeSpan.FromHours(9)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromHours(9) |
| 60 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText="기존 Review Offset CSV · 합성 검증 자료 · 원측정 및 미저장 후보 별도" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunExistingFinalCsvBehavior` · L64–92

[tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:64–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L64-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunExistingFinalCsvBehavior(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 66 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | ExistingCsvState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 66 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 66 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | view.FindName | unresolved | None |
| 70 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 71 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | view.FindName | unresolved | None |
| 72 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 72 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | view.FindName | unresolved | None |
| 72 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 73 | Test | candidate | OverloadResolutionFailure |
| 73 | view.FindName | unresolved | None |
| 73 | ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains | unresolved | None |
| 73 | view.FindName | unresolved | None |
| 74 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains | unresolved | None |
| 74 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString | unresolved | None |
| 74 | view.FindName | unresolved | None |
| 74 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains | unresolved | None |
| 74 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString | unresolved | None |
| 74 | view.FindName | unresolved | None |
| 75 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | view.FindName | unresolved | None |
| 76 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | new string | resolved | string.String(char, int) |
| 78 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 78 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains | unresolved | None |
| 79 | view.FindName | unresolved | None |
| 79 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 83 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 85 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains | unresolved | None |
| 86 | view.FindName | unresolved | None |
| 87 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 87 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains | unresolved | None |
| 88 | view.FindName | unresolved | None |
| 88 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains | unresolved | None |
| 88 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString | unresolved | None |
| 88 | view.FindName | unresolved | None |
| 89 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 90 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 91 | host.Close | unresolved | None |
| 91 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 66 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExistingCsvState() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 66 | local-declaration | 지역 변수를 선언합니다: var state=ExistingCsvState(); |
| 66 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 66 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 66 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: state=ExistingCsvState() |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 67 | try | 예외 처리 범위입니다: try |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 69 | local-declaration | 지역 변수를 선언합니다: var plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 70 | local-declaration | 지역 변수를 선언합니다: var original=JsonSerializer.Serialize(state.Points); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: original=JsonSerializer.Serialize(state.Points) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_constructor_fixed_measurement_mode",MeasurementMapMode(view)=="level"&&plot.DataKind=="WORKING"&&view.FindName("ColorFilter") is null) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ColorFilter") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_saved_data_is_metadata_not_measurement_projection",Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All(point=>point.WorkingXUm==state.Po… |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All(point=>point.WorkingXUm==state.Points.Single(raw=>raw.Key==point.Key).WorkingXUm) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(raw=>raw.Key==point.Key) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_badge_visible_with_closed_side_panels",((Border)view.FindName("FinalCsvSourceBadge")).IsVisible&&((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains(state.FinalOffsetFileName)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains(state.FinalOffsetFileName) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceText") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_badge_tooltip_preserves_path_sha",((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains(state.FinalOffsetFilePath)&&((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString… |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains(state.FinalOffsetFilePath) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains(state.FinalOffsetContentSha256) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_table_has_measurement_only_no_offset_column",view.FindName("ResultOffsetColumn") is null) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultOffsetColumn") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","NG") |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","ORIGINAL") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"CaptureWorkspaceView") |
| 77 | local-declaration | 지역 변수를 선언합니다: var bookmark=Invoke(view,"CaptureWorkspaceView")!; |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: bookmark=Invoke(view,"CaptureWorkspaceView")! |
| 78 | assignment | 값을 대상에 대입합니다: Version=401 |
| 78 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="new_reviewoffset.csv" |
| 78 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId="NEW" |
| 78 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256=new string('f',64) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('f',64) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(changed) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 78 | local-declaration | 지역 변수를 선언합니다: var changed=state with{Version=401,FinalOffsetFileName="new_reviewoffset.csv",FinalOffsetRevisionId="NEW",FinalOffsetContentSha256=new string('f',64)}; |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: changed=state with{Version=401,FinalOffsetFileName="new_reviewoffset.csv",FinalOffsetRevisionId="NEW",FinalOffsetContentSha256=new string('f',64)} |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_metadata_updates_without_recoloring_measurement",((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("new_reviewoffset.csv")&&MeasurementMapMode(view)=="level"&&plot.DataKind=="ORIGINAL") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("new_reviewoffset.csv") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceText") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_user_judge_and_original_scope_survive_same_frame_reload",Field<string>(view,"_judge")=="NG"&&Field<bool>(view,"_scatterOriginal")) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_judge") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view,"_scatterOriginal") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"JudgeFilter","ALL") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"RestoreWorkspaceView",bookmark) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_file_bookmark_restores_judge_and_original_scope",Field<string>(view,"_judge")=="NG"&&plot.DataKind=="ORIGINAL"&&MeasurementMapMode(view)=="level") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view,"_judge") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 83 | assignment | 값을 대상에 대입합니다: Version=402 |
| 83 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 83 | assignment | 값을 대상에 대입합니다: RunId="OTHER" |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(changed with{Version=402,RecipeId="OTHER",RunId="OTHER"}) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_new_model_defaults_measurement_working",MeasurementMapMode(view)=="level"&&plot.DataKind=="WORKING") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 85 | assignment | 값을 대상에 대입합니다: Version=403 |
| 85 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=true |
| 85 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="" |
| 85 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath="" |
| 85 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText="저장 파일 없음" |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=403,HasFinalOffsetSnapshot=true,FinalOffsetFileName="",FinalOffsetFilePath="",FinalOffsetStatusText="저장 파일 없음"}) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_no_file_is_explicit_but_does_not_erase_raw",((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("없음")&&plot.Metrics.Count>0) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("없음") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceText") |
| 87 | assignment | 값을 대상에 대입합니다: Version=404 |
| 87 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=false |
| 87 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="" |
| 87 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath="" |
| 87 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText="최종 저장값 조회 실패" |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=404,HasFinalOffsetSnapshot=false,FinalOffsetFileName="",FinalOffsetFilePath="",FinalOffsetStatusText="최종 저장값 조회 실패"}) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_failure_distinguished_from_no_file",((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("확인 필요")&&((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains("조회 실패")) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("확인 필요") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceText") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains("조회 실패") |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_no_display_action_mutates_source_or_calls_backend",fake.Calls.Count==0&&JsonSerializer.Serialize(state.Points)==original) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{existingCsvRemainsMetadata=true,workingPopulation=plot.Metrics.Count}) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 91 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunExistingFinalCsvBehavior"]
 N0["L67 try"]
 M -->|포함| N0
 N1["L91 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunExistingFinalCsvLayouts` · L94–107

[tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:94–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L94-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunExistingFinalCsvLayouts(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 98 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 98 | ExistingCsvState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 98 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | view.FindName | unresolved | None |
| 101 | view.FindName | unresolved | None |
| 101 | view.FindName | unresolved | None |
| 102 | Test | candidate | OverloadResolutionFailure |
| 103 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | ResourceColor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Render | candidate | OverloadResolutionFailure |
| 104 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 104 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 105 | host.Close | unresolved | None |
| 105 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 96 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 96 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[]{(W:1120d,H:560d,Name:"notebook"),(W:1490d,H:900d,Name:"wide")}) |
| 98 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(ExistingCsvState()) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExistingCsvState() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,size.W,size.H) |
| 98 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(ExistingCsvState()); |
| 98 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 98 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view,size.W,size.H); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(ExistingCsvState()) |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view,size.W,size.H) |
| 99 | try | 예외 처리 범위입니다: try |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 101 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 101 | local-declaration | 지역 변수를 선언합니다: var badge=(Border)view.FindName("FinalCsvSourceBadge"); |
| 101 | local-declaration | 지역 변수를 선언합니다: var scroll=(ScrollViewer)view.FindName("WorkspaceScroll"); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: badge=(Border)view.FindName("FinalCsvSourceBadge") |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: scroll=(ScrollViewer)view.FindName("WorkspaceScroll") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_metadata_badge_does_not_displace_map_"+theme+size.Name,badge.IsVisible&&badge.ActualHeight<35&&map.ActualWidth>=350&&map.ActualHeight>=350&&scroll.ScrollableHeight<=1) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("existing_csv_theme_keeps_fixed_measurement_view_"+theme+size.Name,MeasurementMapMode(view)=="level"&&fake.Calls.Count==0&&ResourceColor("PanelBackgroundBrush")== (theme=="Dark"?"#FF20262D":"#FFFFFFFF")) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResourceColor("PanelBackgroundBrush") |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: theme=="Dark"?"#FF20262D":"#FFFFFFFF" |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"existing-csv-"+size.Name+"-"+theme.ToLowerInvariant()+".png") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{theme,size.Name,map.ActualWidth,map.ActualHeight}) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 105 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunExistingFinalCsvLayouts"]
 N0["L96 foreach"]
 M -->|포함| N0
 N1["L96 foreach"]
 M -->|포함| N1
 N2["L99 try"]
 N0 -->|포함| N2
 N3["L105 finally"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
