# tests/ManualInspection/UiHarness/FinalOffsetCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | e2ef6cefdc7bac061970b2ee54bcf478559d70926d20a1b0eac6668bbceded12 |
| 파일 분류 | code |
| 원본 크기/행 | 7,774 bytes / 92 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/FinalOffsetCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/caa37eb9c061cc1f2c23.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–92 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| FinalOffsetCases | MethodDeclaration | L12–27 | int Program.FinalOffsetCases() |
| FinalOffsetFixture | MethodDeclaration | L29–52 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.FinalOffsetFixture() |
| RunFinalOffsetDisplayCases | MethodDeclaration | L54–73 | void Program.RunFinalOffsetDisplayCases(System.Collections.Generic.List<object>) |
| RunFinalOffsetLayoutCases | MethodDeclaration | L75–89 | void Program.RunFinalOffsetLayoutCases(System.Collections.Generic.List<object>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `FinalOffsetCases` · L12–27

[tests/ManualInspection/UiHarness/FinalOffsetCases.cs:12–27](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L12-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.FinalOffsetCases() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/FinalOffsetCases.cs:219:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new List<object> | resolved | System.Collections.Generic.List<object>.List() |
| 17 | RunFinalOffsetDisplayCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | RunFinalOffsetLayoutCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 22 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 22 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 22 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 22 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 22 | File.ReadAllBytes | unresolved | None |
| 22 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 25 | File.WriteAllText | unresolved | None |
| 25 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 25 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks, System.Collections.Generic.List<object> observations,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 25 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 26 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<object>() |
| 14 | local-declaration | 지역 변수를 선언합니다: var observations=new List<object>(); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: observations=new List<object>() |
| 15 | try | 예외 처리 범위입니다: try |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunFinalOffsetDisplayCases(observations) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunFinalOffsetLayoutCases(observations) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offsets_unexpected_exception",false,error.ToString()) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 20 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 21 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"}; |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs","Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs"} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file))) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,file)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,file) |
| 22 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(file=>file,file=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,file)))).ToLowerInvariant()) |
| 23 | local-declaration | 지역 변수를 선언합니다: var report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual source-linked WPF views and current theme resources with immutable synthetic saved-offset metad |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: report=new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,observations,sourceHashes=hashes, scope="Actual source-linked WPF views and current theme resources with immutable synthetic saved-offset metadata  |
| 25 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-final-offsets-results.json"),JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true})) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-final-offsets-results.json") |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report,new JsonSerializerOptions{WriteIndented=true}) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Final offsets UI: {Checks.Count-_failures}/{Checks.Count}") |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FinalOffsetCases"]
 N0["L15 try"]
 M -->|포함| N0
 N1["L20 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FinalOffsetFixture` · L29–52

[tests/ManualInspection/UiHarness/FinalOffsetCases.cs:29–52](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L29-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.FinalOffsetFixture() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/FinalOffsetCases.cs:219:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | indices.Select((n,i)=>initial.Points[n] with { WorkingJudge=i==1?"NG":i==2?"UNMEASURED":"OK",WorkingXUm=i==1?.01:i==2?null:.1+i,WorkingYUm=i==2?null:-.2-i, OriginalJudge=i==1?"NG":"OK",OriginalXUm=.3+i,OriginalYUm=-.4-i, BaseXUm=900+i,BaseYUm=-800-i,HasAppliedOffset=true,IsMasked=i==7, IsMeasurementOffsetInitialized=i==2,IsMeasurementStateCleared=i… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 32 | indices.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<int, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 44 | points.Select((p,i)=>(p.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.UI.Views.CManualInspectionUiOffset> System.Collections.Generic.IEnumerable<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)>.ToDictionary<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value), string, Drilling.UI.Views.CManualInspectionUiOffset>(System.Func<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value), string>, System.Func<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value), Drilling.UI.Views.CManualInspectionUiOffset>, System.Collections.Generic.IEqualityComparer<string>?) |
| 44 | points.Select | resolved | System.Collections.Generic.IEnumerable<(string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, (string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, (string Key, Drilling.UI.Views.CManualInspectionUiOffset Value)>) |
| 44 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:28 |
| 45 | points.Where((_,i)=>i!=5).Select(p=>p.Key).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 45 | points.Where((_,i)=>i!=5).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 45 | points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, bool>) |
| 46 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 48 | new string | resolved | string.String(char, int) |
| 49 | new DateTimeOffset | resolved | System.DateTimeOffset.DateTimeOffset(int, int, int, int, int, int, System.TimeSpan) |
| 49 | TimeSpan.FromHours | resolved | System.TimeSpan System.TimeSpan.FromHours(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(160) |
| 31 | local-declaration | 지역 변수를 선언합니다: var initial=Snapshot(160); |
| 31 | local-declaration | 지역 변수를 선언합니다: int[] indices=[1,2,3,4,5,6,80,81]; |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: initial=Snapshot(160) |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: indices=[1,2,3,4,5,6,80,81] |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indices.Select((n,i)=>initial.Points[n] with { WorkingJudge=i==1?"NG":i==2?"UNMEASURED":"OK",WorkingXUm=i==1?.01:i==2?null:.1+i,WorkingYUm=i==2?null:-.2-i, OriginalJudge=i==1?"NG":"OK",OriginalXUm=.3+i,OriginalYUm=-.4-i,… |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: indices.Select((n,i)=>initial.Points[n] with { WorkingJudge=i==1?"NG":i==2?"UNMEASURED":"OK",WorkingXUm=i==1?.01:i==2?null:.1+i,WorkingYUm=i==2?null:-.2-i, OriginalJudge=i==1?"NG":"OK",OriginalXUm=.3+i,OriginalYUm=-.4-i,… |
| 32 | local-declaration | 지역 변수를 선언합니다: var points=indices.Select((n,i)=>initial.Points[n] with { WorkingJudge=i==1?"NG":i==2?"UNMEASURED":"OK",WorkingXUm=i==1?.01:i==2?null:.1+i,WorkingYUm=i==2?null:-.2-i, OriginalJudge=i==1?"NG":"OK",OriginalXUm=.3+i,OriginalYUm=-.4-i |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: points=indices.Select((n,i)=>initial.Points[n] with { WorkingJudge=i==1?"NG":i==2?"UNMEASURED":"OK",WorkingXUm=i==1?.01:i==2?null:.1+i,WorkingYUm=i==2?null:-.2-i, OriginalJudge=i==1?"NG":"OK",OriginalXUm=.3+i,OriginalYUm=-.4-i, Ba |
| 34 | assignment | 값을 대상에 대입합니다: WorkingJudge=i==1?"NG":i==2?"UNMEASURED":"OK" |
| 34 | assignment | 값을 대상에 대입합니다: WorkingXUm=i==1?.01:i==2?null:.1+i |
| 34 | assignment | 값을 대상에 대입합니다: WorkingYUm=i==2?null:-.2-i |
| 34 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1?"NG":i==2?"UNMEASURED":"OK" |
| 34 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==2?"UNMEASURED":"OK" |
| 34 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1?.01:i==2?null:.1+i |
| 34 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==2?null:.1+i |
| 34 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==2?null:-.2-i |
| 35 | assignment | 값을 대상에 대입합니다: OriginalJudge=i==1?"NG":"OK" |
| 35 | assignment | 값을 대상에 대입합니다: OriginalXUm=.3+i |
| 35 | assignment | 값을 대상에 대입합니다: OriginalYUm=-.4-i |
| 35 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1?"NG":"OK" |
| 36 | assignment | 값을 대상에 대입합니다: BaseXUm=900+i |
| 36 | assignment | 값을 대상에 대입합니다: BaseYUm=-800-i |
| 36 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 36 | assignment | 값을 대상에 대입합니다: IsMasked=i==7 |
| 37 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=i==2 |
| 37 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=i==2 |
| 38 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 38 | assignment | 값을 대상에 대입합니다: ReferenceKey="" |
| 38 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 38 | assignment | 값을 대상에 대입합니다: CandidateXUm=1000+i |
| 38 | assignment | 값을 대상에 대입합니다: CandidateYUm=-1000-i |
| 40 | local-declaration | 지역 변수를 선언합니다: double[] xs=[10,2,20,0,0,0,-4,4],ys=[-5,3,7,0,0,0,6,2]; |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: xs=[10,2,20,0,0,0,-4,4] |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: ys=[-5,3,7,0,0,0,6,2] |
| 41 | return | 호출자에게 값 또는 제어를 반환합니다: return initial with { Version=300,Points=points,HasFinalOffsetSnapshot=true, FinalOffsetPoints=points.Select((p,i)=>(p.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.Ordinal) |
| 43 | assignment | 값을 대상에 대입합니다: Version=300 |
| 43 | assignment | 값을 대상에 대입합니다: Points=points |
| 43 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=true |
| 44 | assignment | 값을 대상에 대입합니다: FinalOffsetPoints=points.Select((p,i)=>(p.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.Ordinal) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((p,i)=>(p.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.Ordinal) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((p,i)=>(p.Key,Value:new CManualInspectionUiOffset(xs[i],ys[i]))) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(xs[i],ys[i]) |
| 45 | assignment | 값을 대상에 대입합니다: FinalAppliedPointKeys=points.Where((_,i)=>i!=5).Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where((_,i)=>i!=5).Select(p=>p.Key).ToHashSet(StringComparer.Ordinal) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where((_,i)=>i!=5).Select(p=>p.Key) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Where((_,i)=>i!=5) |
| 46 | assignment | 값을 대상에 대입합니다: FinalInitializedPointKeys=new HashSet<string>([points[4].Key,points[5].Key],StringComparer.Ordinal) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>([points[4].Key,points[5].Key],StringComparer.Ordinal) |
| 47 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath=@"C:\SyntheticOnly\Config\RECIPE\A3_QA_reviewoffset\20261124_151100_001_reviewoffset.csv" |
| 48 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="20261124_151100_001_reviewoffset.csv" |
| 48 | assignment | 값을 대상에 대입합니다: FinalOffsetContentSha256=new string('a',64) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('a',64) |
| 49 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId="SAVED-A" |
| 49 | assignment | 값을 대상에 대입합니다: FinalOffsetSavedAt=new DateTimeOffset(2026,11,24,15,11,0,TimeSpan.FromHours(9)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DateTimeOffset(2026,11,24,15,11,0,TimeSpan.FromHours(9)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromHours(9) |
| 50 | assignment | 값을 대상에 대입합니다: FinalOffsetRowCount=7 |
| 50 | assignment | 값을 대상에 대입합니다: FinalOffsetInitializedRowCount=1 |
| 50 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText="합성 최신 저장 보정 · DESIGN µm · 작업 초안과 별도" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunFinalOffsetDisplayCases` · L54–73

[tests/ManualInspection/UiHarness/FinalOffsetCases.cs:54–73](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L54-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunFinalOffsetDisplayCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/FinalOffsetCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 56 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | FinalOffsetFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 56 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 56 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | view.FindName | unresolved | None |
| 59 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 60 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | view.FindName | unresolved | None |
| 60 | view.FindName | unresolved | None |
| 60 | view.FindName | unresolved | None |
| 61 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | view.FindName | unresolved | None |
| 61 | ((TextBlock)view.FindName("FinalOffsetFileText")).ToolTip.ToString()!.Contains | unresolved | None |
| 61 | ((TextBlock)view.FindName("FinalOffsetFileText")).ToolTip.ToString | unresolved | None |
| 61 | view.FindName | unresolved | None |
| 62 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 62 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | view.FindName | unresolved | None |
| 62 | state.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 63 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains | unresolved | None |
| 64 | view.FindName | unresolved | None |
| 64 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 66 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 68 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains | unresolved | None |
| 69 | ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString | unresolved | None |
| 69 | view.FindName | unresolved | None |
| 69 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 72 | host.Close | unresolved | None |
| 72 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinalOffsetFixture() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 56 | local-declaration | 지역 변수를 선언합니다: var state=FinalOffsetFixture(); |
| 56 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 56 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 56 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: state=FinalOffsetFixture() |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 57 | try | 예외 처리 범위입니다: try |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 59 | local-declaration | 지역 변수를 선언합니다: var plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 59 | local-declaration | 지역 변수를 선언합니다: var raw=JsonSerializer.Serialize(state.Points); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: raw=JsonSerializer.Serialize(state.Points) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_metadata_retained_without_color_or_scatter_modes",view.FindName("ShowFinalOffsetsButton") is null&&view.FindName("ColorFilter") is null&&((ComboBox)view.FindName("ScatterDataCombo")).Items.Count==2) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ShowFinalOffsetsButton") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ColorFilter") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterDataCombo") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_metadata_shows_exact_current_saved_csv",((TextBlock)view.FindName("FinalOffsetFileText")).Text==state.FinalOffsetFileName&&((TextBlock)view.FindName("FinalOffsetFileText")).ToolTip.ToString()!.Contains… |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalOffsetFileText") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalOffsetFileText")).ToolTip.ToString()!.Contains(state.FinalOffsetContentSha256) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalOffsetFileText")).ToolTip.ToString() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalOffsetFileText") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_map_is_measurement_not_final_saved_projection",MeasurementMapMode(view)=="level"&&Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All(po… |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all").All(point=>point.WorkingXUm==state.Points.Single(raw=>raw.Key==point.Key).WorkingXUm) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>((CManualInspectionMapControl)view.FindName("PositionMap"),"_all") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Single(raw=>raw.Key==point.Key) |
| 63 | assignment | 값을 대상에 대입합니다: Version=state.Version+1 |
| 63 | assignment | 값을 대상에 대입합니다: FinalOffsetRevisionId="NEW-CSV" |
| 63 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="updated_reviewoffset.csv" |
| 63 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(changed) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 63 | local-declaration | 지역 변수를 선언합니다: var changed=state with{Version=state.Version+1,FinalOffsetRevisionId="NEW-CSV",FinalOffsetFileName="updated_reviewoffset.csv",IsOffsetEditPending=true}; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: changed=state with{Version=state.Version+1,FinalOffsetRevisionId="NEW-CSV",FinalOffsetFileName="updated_reviewoffset.csv",IsOffsetEditPending=true} |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_new_csv_metadata_is_visible_while_working_draft_preserved",((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("updated_reviewoffset.csv")&&fake.Snapshot.IsOffsetEditPending&&MeasurementMapM… |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("FinalCsvSourceText")).Text.Contains("updated_reviewoffset.csv") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceText") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_metadata_refresh_does_not_mutate_raw_or_fake_zero",JsonSerializer.Serialize(fake.Snapshot.Points)==raw&&plot.DataKind=="WORKING") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(fake.Snapshot.Points) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","ORIGINAL") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"CaptureWorkspaceView") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"RestoreWorkspaceView",bookmark) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 66 | local-declaration | 지역 변수를 선언합니다: var bookmark=Invoke(view,"CaptureWorkspaceView")!; |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: bookmark=Invoke(view,"CaptureWorkspaceView")! |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_bookmark_preserves_original_measurement_not_saved_mode",plot.DataKind=="ORIGINAL"&&MeasurementMapMode(view)=="level") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 68 | assignment | 값을 대상에 대입합니다: Version=state.Version+2 |
| 68 | assignment | 값을 대상에 대입합니다: HasFinalOffsetSnapshot=false |
| 68 | assignment | 값을 대상에 대입합니다: FinalOffsetFilePath="" |
| 68 | assignment | 값을 대상에 대입합니다: FinalOffsetFileName="" |
| 68 | assignment | 값을 대상에 대입합니다: FinalOffsetStatusText="조회 실패" |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=state.Version+2,HasFinalOffsetSnapshot=false,FinalOffsetFilePath="",FinalOffsetFileName="",FinalOffsetStatusText="조회 실패"}) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_failed_read_has_explicit_metadata_warning",((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains("실패")&&MeasurementMapMode(view)=="level") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString()!.Contains("실패") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Border)view.FindName("FinalCsvSourceBadge")).ToolTip.ToString() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_offset_display_and_bookmark_send_no_motion_or_save",fake.Calls.Count==0) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{savedCsvMetadataOnly=true,rawPopulation=plot.Metrics.Count}) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 72 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunFinalOffsetDisplayCases"]
 N0["L57 try"]
 M -->|포함| N0
 N1["L72 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunFinalOffsetLayoutCases` · L75–89

[tests/ManualInspection/UiHarness/FinalOffsetCases.cs:75–89](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L75-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunFinalOffsetLayoutCases(System.Collections.Generic.List<object>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/FinalOffsetCases.cs:219:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| observations | System.Collections.Generic.List<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 79 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 79 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 79 | FinalOffsetFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | view.FindName | unresolved | None |
| 82 | view.FindName | unresolved | None |
| 82 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | view.FindName | unresolved | None |
| 83 | view.FindName | unresolved | None |
| 84 | Test | candidate | OverloadResolutionFailure |
| 84 | view.FindName | unresolved | None |
| 85 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | view.FindName | unresolved | None |
| 85 | view.FindName | unresolved | None |
| 86 | Render | candidate | OverloadResolutionFailure |
| 86 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 86 | observations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 87 | host.Close | unresolved | None |
| 87 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Dark","Light"}) |
| 77 | foreach | 컬렉션 요소를 순회합니다: foreach (var size in new[]{(W:1120d,H:560d,Name:"notebook"),(W:1490d,H:900d,Name:"wide")}) |
| 79 | assignment | 값을 대상에 대입합니다: DataContext=new FakeController(FinalOffsetFixture()) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=new FakeController(FinalOffsetFixture())} |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(FinalOffsetFixture()) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinalOffsetFixture() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,size.W,size.H) |
| 79 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=new FakeController(FinalOffsetFixture())}; |
| 79 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view,size.W,size.H); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=new FakeController(FinalOffsetFixture())} |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view,size.W,size.H) |
| 80 | try | 예외 처리 범위입니다: try |
| 82 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("LeftInspectorSection")).IsExpanded=true |
| 82 | assignment | 값을 대상에 대입합니다: ((TabControl)view.FindName("LeftPaneTabs")).SelectedIndex=2 |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftInspectorSection") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LeftPaneTabs") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 83 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 83 | local-declaration | 지역 변수를 선언합니다: var scroll=(ScrollViewer)view.FindName("WorkspaceScroll"); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: scroll=(ScrollViewer)view.FindName("WorkspaceScroll") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_metadata_compact_page_preserves_map_"+theme+size.Name,((TextBlock)view.FindName("FinalOffsetFileText")).IsVisible&&map.ActualWidth>=350&&map.ActualHeight>=150&&scroll.ScrollableHeight<=1) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalOffsetFileText") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("final_metadata_does_not_add_another_action_"+theme+size.Name,view.FindName("FinalCsvSourceBadge") is Border&&view.FindName("ShowFinalOffsetsButton") is null) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FinalCsvSourceBadge") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ShowFinalOffsetsButton") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"final-metadata-"+size.Name+"-"+theme.ToLowerInvariant()+".png") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observations.Add(new{theme,size.Name,map.ActualWidth,map.ActualHeight}) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 87 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunFinalOffsetLayoutCases"]
 N0["L77 foreach"]
 M -->|포함| N0
 N1["L77 foreach"]
 M -->|포함| N1
 N2["L80 try"]
 N0 -->|포함| N2
 N3["L87 finally"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/FinalOffsetCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
