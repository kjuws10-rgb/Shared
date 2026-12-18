# tests/ManualInspection/ControllerHarness/PresentationCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 0edbbed3dbd505982f4bdd8f43cd0b7d54a2c3cc460815268f40a7047b007007 |
| 파일 분류 | code |
| 원본 크기/행 | 5,231 bytes / 72 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/PresentationCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/0066666f24df370e6289.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–72 | Program |
| PresentationClock | ClassDeclaration | 9–14 | PresentationClock: TimeProvider |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| PresentationObservations | FieldDeclaration | L8–8 | System.Collections.Generic.List<object> Program.PresentationObservations |
| Ticks | FieldDeclaration | L11–11 | long Program.PresentationClock.Ticks |
| TimestampFrequency | PropertyDeclaration | L12–12 | long Program.PresentationClock.TimestampFrequency |
| GetTimestamp | MethodDeclaration | L13–13 | long Program.PresentationClock.GetTimestamp() |
| PresentationFixture | MethodDeclaration | L15–24 | (Program.FakeBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller, Program.PresentationClock Clock) Program.PresentationFixture() |
| RunPresentationChecks | MethodDeclaration | L25–71 | System.Threading.Tasks.Task Program.RunPresentationChecks() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `PresentationObservations` · L8–8

[tests/ManualInspection/ControllerHarness/PresentationCases.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.PresentationObservations |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/PresentationCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: PresentationObservations = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Ticks` · L11–11

[tests/ManualInspection/ControllerHarness/PresentationCases.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Program.PresentationClock.Ticks |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/PresentationCases.cs:244:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TimestampFrequency` · L12–12

[tests/ManualInspection/ControllerHarness/PresentationCases.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Program.PresentationClock.TimestampFrequency |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | long |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/PresentationCases.cs:244:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetTimestamp` · L13–13

[tests/ManualInspection/ControllerHarness/PresentationCases.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Program.PresentationClock.GetTimestamp() |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | long |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/PresentationCases.cs:244:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PresentationFixture` · L15–24

[tests/ManualInspection/ControllerHarness/PresentationCases.cs:15–24](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L15-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Program.FakeBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller, Program.PresentationClock Clock) Program.PresentationFixture() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (Program.FakeBackend Backend, Drilling.UI.Menu.Menus.CManualInspectionController Controller, Program.PresentationClock Clock) |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/PresentationCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new FakeBackend | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 17 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 17 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 19 | Enumerable.Range(1,4000).Select(i=>new ST_MANUAL_POINT("V"+i,1,1,i,11,i*.001,.1) { Row=(i-1)/120,Column=(i-1)%120,Source="MEASURED",Judge="OK",ErrorXUm=.1,ErrorYUm=.2, OriginalMeasurement=new("OK",.1,.2,"INITIAL-V"+i,context.RecipeId,context.RunId,context.CoordinateSignature),MeasurementVersion=1 }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 19 | Enumerable.Range(1,4000).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 19 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 19 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 21 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 22 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 23 | new PresentationClock | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeBackend(Path.Combine(Root,Guid.NewGuid().ToString("N")),false,false) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Root,Guid.NewGuid().ToString("N")) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 17 | local-declaration | 지역 변수를 선언합니다: var f = new FakeBackend(Path.Combine(Root,Guid.NewGuid().ToString("N")),false,false); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: f = new FakeBackend(Path.Combine(Root,Guid.NewGuid().ToString("N")),false,false) |
| 18 | local-declaration | 지역 변수를 선언합니다: var context=f.Source.Context; |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: context=f.Source.Context |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,4000) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,4000).Select(i=>new ST_MANUAL_POINT("V"+i,1,1,i,11,i*.001,.1) { Row=(i-1)/120,Column=(i-1)%120,Source="MEASURED",Judge="OK",ErrorXUm=.1,ErrorYUm=.2, OriginalMeasurement=new("OK",.1,.2,"INITIAL-V"+i,con… |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1,4000).Select(i=>new ST_MANUAL_POINT("V"+i,1,1,i,11,i*.001,.1) { Row=(i-1)/120,Column=(i-1)%120,Source="MEASURED",Judge="OK",ErrorXUm=.1,ErrorYUm=.2, OriginalMeasurement=new("OK",.1,.2,"INITIAL-V"+i,con… |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT("V"+i,1,1,i,11,i*.001,.1) { Row=(i-1)/120,Column=(i-1)%120,Source="MEASURED",Judge="OK",ErrorXUm=.1,ErrorYUm=.2, OriginalMeasurement=new("OK",.1,.2,"INITIAL-V"+i,context.RecipeId,context.RunId,context… |
| 19 | local-declaration | 지역 변수를 선언합니다: var points=Enumerable.Range(1,4000).Select(i=>new ST_MANUAL_POINT("V"+i,1,1,i,11,i*.001,.1) { Row=(i-1)/120,Column=(i-1)%120,Source="MEASURED",Judge="OK",ErrorXUm=.1,ErrorYUm=.2, OriginalMeasurement=new("OK",.1,.2,"INITIAL-V"+i,co |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: points=Enumerable.Range(1,4000).Select(i=>new ST_MANUAL_POINT("V"+i,1,1,i,11,i*.001,.1) { Row=(i-1)/120,Column=(i-1)%120,Source="MEASURED",Judge="OK",ErrorXUm=.1,ErrorYUm=.2, OriginalMeasurement=new("OK",.1,.2,"INITIAL-V"+i,contex |
| 20 | assignment | 값을 대상에 대입합니다: Row=(i-1)/120 |
| 20 | assignment | 값을 대상에 대입합니다: Column=(i-1)%120 |
| 20 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 20 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 20 | assignment | 값을 대상에 대입합니다: ErrorXUm=.1 |
| 20 | assignment | 값을 대상에 대입합니다: ErrorYUm=.2 |
| 21 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=new("OK",.1,.2,"INITIAL-V"+i,context.RecipeId,context.RunId,context.CoordinateSignature) |
| 21 | assignment | 값을 대상에 대입합니다: MeasurementVersion=1 |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("OK",.1,.2,"INITIAL-V"+i,context.RecipeId,context.RunId,context.CoordinateSignature) |
| 22 | assignment | 값을 대상에 대입합니다: f.Source=f.Source with {Points=points,Values=points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero)} |
| 22 | assignment | 값을 대상에 대입합니다: Points=points |
| 22 | assignment | 값을 대상에 대입합니다: Values=points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero) |
| 23 | assignment | 값을 대상에 대입합니다: f.NewX=7 |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new PresentationClock() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(f,presentationTime:clock) |
| 23 | local-declaration | 지역 변수를 선언합니다: var clock=new PresentationClock(); |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,new CManualInspectionController(f,presentationTime:clock),clock); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: clock=new PresentationClock() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunPresentationChecks` · L25–71

[tests/ManualInspection/ControllerHarness/PresentationCases.cs:25–71](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/ControllerHarness/PresentationCases.cs#L25-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunPresentationChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/PresentationCases.cs:125:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | Check | candidate | OverloadResolutionFailure |
| 29 | PresentationFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 32 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | c.Snapshot.Points.Take(120).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 34 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 34 | c.Snapshot.Points.Skip(120).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 34 | c.Snapshot.Points.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Skip<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 35 | True | candidate | OverloadResolutionFailure |
| 36 | PresentationObservations.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |
| 38 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | c.Snapshot.CandidateRows.Single | resolved | Drilling.UI.Views.CManualInspectionUiCandidateRow System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiCandidateRow>.Single<Drilling.UI.Views.CManualInspectionUiCandidateRow>() |
| 41 | Check | candidate | OverloadResolutionFailure |
| 43 | PresentationFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | c.Snapshot.Points.Take(3).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 46 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 47 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | c.Snapshot.Points.Take(120).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 48 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 50 | Check | candidate | OverloadResolutionFailure |
| 52 | PresentationFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | new List<int> | resolved | System.Collections.Generic.List<int>.List() |
| 54 | observed.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |
| 55 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | observed.Contains | resolved | bool System.Collections.Generic.List<int>.Contains(int) |
| 56 | observed.Contains | resolved | bool System.Collections.Generic.List<int>.Contains(int) |
| 56 | observed.Any | resolved | bool System.Collections.Generic.IEnumerable<int>.Any<int>(System.Func<int, bool>) |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | c.Snapshot.Points.Take(120).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 57 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 59 | Check | candidate | OverloadResolutionFailure |
| 61 | PresentationFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | c.RequestStop | resolved | void Drilling.UI.Menu.Menus.CManualInspectionController.RequestStop() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1435 |
| 63 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | f.CancelObserved.Task.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 64 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | c.Snapshot.Points.Take(3).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 65 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |
| 66 | c.StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.StopAsync() · Drilling.UI/Menu/Menus/CManualInspectionController.cs:1451 |
| 66 | True | candidate | OverloadResolutionFailure |
| 67 | f.Release.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 67 | Task.WhenAll(running,stopping).WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 67 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(params System.ReadOnlySpan<System.Threading.Tasks.Task>) |
| 67 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 68 | True | candidate | OverloadResolutionFailure |
| 69 | True | candidate | OverloadResolutionFailure |
| 69 | c.Snapshot.Points.Take(3).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 69 | c.Snapshot.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Take<Drilling.UI.Views.CManualInspectionUiPoint>(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | await | 비동기 완료를 기다립니다: await Check("presentation_flying_burst_coalesces_large_matrix_without_dropping_any_measurement",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var rebuilds=0;IReadOnl |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("presentation_flying_burst_coalesces_large_matrix_without_dropping_any_measurement",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var rebuilds=0;IRea… |
| 29 | assignment | 값을 대상에 대입합니다: var(f,c,clock)=PresentationFixture() |
| 29 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationFixture() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 30 | local-declaration | 지역 변수를 선언합니다: var rebuilds=0; |
| 30 | local-declaration | 지역 변수를 선언합니다: IReadOnlyList<CManualInspectionUiPoint> prior=c.Snapshot.Points; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: rebuilds=0 |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: prior=c.Snapshot.Points |
| 31 | assignment | 값을 대상에 대입합니다: prior=c.Snapshot.Points |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(prior,c.Snapshot.Points) |
| 31 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>{if(!ReferenceEquals(prior,c.Snapshot.Points)){rebuilds++;prior=c.Snapshot.Points;}} |
| 31 | if | 조건에 따라 분기합니다: if (!ReferenceEquals(prior,c.Snapshot.Points)) |
| 32 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 32 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.FlyingKeys.Count==120&&c.Snapshot.CompletedCount==120&&!c.Snapshot.HasIncomplete&&!c.IsBusy) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Take(120).All(p=>p.WorkingXUm==7)&&c.Snapshot.Points.Skip(120).All(p=>p.WorkingXUm==.1)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(120).All(p=>p.WorkingXUm==7) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(120) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Skip(120).All(p=>p.WorkingXUm==.1) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Skip(120) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rebuilds<=6&&f.Saves==0&&clock.Ticks==0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationObservations.Add(new { matrixPoints=4000,receivedPoints=120,fullMatrixPublications=rebuilds, clock="deterministic fixed presentation clock",allMeasurementsRetained=true,deviceTimingChanged=false }) |
| 38 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["V120"]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.Calculate,["V120"]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.CandidateRows.Single().FinalXUm,7) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.CandidateRows.Single() |
| 41 | await | 비동기 완료를 기다립니다: await Check("presentation_error_flushes_all_recorded_points_and_preserves_remaining",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);f.FailKey="V4"; await Throws(()=>Do |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("presentation_error_flushes_all_recorded_points_and_preserves_remaining",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe);f.FailKey="V4"; await Throws(()… |
| 43 | assignment | 값을 대상에 대입합니다: var(f,c,clock)=PresentationFixture() |
| 43 | assignment | 값을 대상에 대입합니다: f.FailKey="V4" |
| 43 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationFixture() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 44 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 44 | await | 비동기 완료를 기다립니다: await Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"})) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"})) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&c.Snapshot.CompletedCount==3&&c.Snapshot.RemainingCount==117) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Take(3).All(p=>p.WorkingXUm==7)&&c.Snapshot.Points[3].WorkingXUm==.1&&f.Saves==0) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(3).All(p=>p.WorkingXUm==7) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(3) |
| 47 | assignment | 값을 대상에 대입합니다: f.FailKey=null |
| 47 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.Snapshot.HasIncomplete&&c.Snapshot.CompletedCount==117&&c.Snapshot.Points.Take(120).All(p=>p.WorkingXUm==7)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(120).All(p=>p.WorkingXUm==7) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(120) |
| 50 | await | 비동기 완료를 기다립니다: await Check("presentation_elapsed_budget_exposes_intermediate_progress_and_immediate_last_result",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var observed=new List |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("presentation_elapsed_budget_exposes_intermediate_progress_and_immediate_last_result",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var observed=new … |
| 52 | assignment | 값을 대상에 대입합니다: var(f,c,clock)=PresentationFixture() |
| 52 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationFixture() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>() |
| 53 | local-declaration | 지역 변수를 선언합니다: var observed=new List<int>(); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: observed=new List<int>() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observed.Add(c.Snapshot.CompletedCount) |
| 54 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: c.Changed+=(_,_)=>{observed.Add(c.Snapshot.CompletedCount);clock.Ticks+=80;} |
| 54 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: clock.Ticks+=80 |
| 55 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 55 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(observed.Contains(1)&&observed.Contains(120)&&observed.Any(n=>n>1&&n<120)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observed.Contains(1) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observed.Contains(120) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: observed.Any(n=>n>1&&n<120) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Take(120).All(p=>p.WorkingXUm==7)&&c.Snapshot.CompletedCount==120&&!c.IsBusy) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(120).All(p=>p.WorkingXUm==7) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(120) |
| 59 | await | 비동기 완료를 기다립니다: await Check("presentation_stop_flushes_pending_points_before_delayed_device_cleanup",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); f.PointHook=key=>{if(key=="V4"){f. |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("presentation_stop_flushes_pending_points_before_delayed_device_cleanup",async()=> { var(f,c,clock)=PresentationFixture();await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); f.PointHook=key=>{if(key=="V4"… |
| 61 | assignment | 값을 대상에 대입합니다: var(f,c,clock)=PresentationFixture() |
| 61 | await | 비동기 완료를 기다립니다: await Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PresentationFixture() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 62 | assignment | 값을 대상에 대입합니다: f.PointHook=key=>{if(key=="V4"){f.Hold=true;c.RequestStop();}} |
| 62 | assignment | 값을 대상에 대입합니다: f.Hold=true |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.RequestStop() |
| 62 | if | 조건에 따라 분기합니다: if (key=="V4") |
| 63 | assignment | 값을 대상에 대입합니다: MeasurementMode="FLYING" |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}) |
| 63 | local-declaration | 지역 변수를 선언합니다: var running=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: running=Do(c,EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,["V1"],r=>r with{MeasurementMode="FLYING"}) |
| 64 | await | 비동기 완료를 기다립니다: await f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.CancelObserved.Task.WaitAsync(TimeSpan.FromSeconds(3)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.IsBusy&&c.Snapshot.CompletedCount==3&&c.Snapshot.Points.Take(3).All(p=>p.WorkingXUm==7)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(3).All(p=>p.WorkingXUm==7) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(3) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.StopAsync() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!stopping.IsCompleted&&f.StopCalls>=1&&f.Saves==0) |
| 66 | local-declaration | 지역 변수를 선언합니다: var stopping=c.StopAsync(); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: stopping=c.StopAsync() |
| 67 | await | 비동기 완료를 기다립니다: await Task.WhenAll(running,stopping).WaitAsync(TimeSpan.FromSeconds(3)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Release.TrySetResult() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(running,stopping).WaitAsync(TimeSpan.FromSeconds(3)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(running,stopping) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.IsBusy&&c.Snapshot.HasIncomplete&&c.Snapshot.CompletedCount==3&&c.Snapshot.RemainingCount==117) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.Take(3).All(p=>p.WorkingXUm==7)&&c.Snapshot.Points[3].WorkingXUm==.1&&f.Saves==0) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(3).All(p=>p.WorkingXUm==7) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Take(3) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunPresentationChecks"]
 N0["L31 if"]
 M -->|포함| N0
 N1["L62 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/PresentationCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
