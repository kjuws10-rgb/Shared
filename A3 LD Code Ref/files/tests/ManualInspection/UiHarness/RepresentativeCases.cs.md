# tests/ManualInspection/UiHarness/RepresentativeCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 70d503ccf1503b3cde946bf0a2b4f5207d1cce240fe558fa7aa7212b8b225046 |
| 파일 분류 | code |
| 원본 크기/행 | 9,284 bytes / 97 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/afe223d347d288799bcd.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–97 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Representative | MethodDeclaration | L10–96 | int Program.Representative() |
| Find | LocalFunctionStatement | L36–36 | T Find<T>(string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `Representative` · L10–96

[tests/ManualInspection/UiHarness/RepresentativeCases.cs:10–96](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L10-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Representative() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeCases.cs:163:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | basis.Points.First | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.First<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 32 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 33 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 34 | new Window | unresolved | None |
| 35 | window.Show | unresolved | None |
| 35 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Find<Expander> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | basis.Points.Select(p=>p.Key==seed.Key?item.Point:p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 41 | basis.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 42 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 42 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 43 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Test | candidate | OverloadResolutionFailure |
| 44 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Invoke | candidate | OverloadResolutionFailure |
| 45 | new RoutedEventArgs | unresolved | None |
| 45 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Test | candidate | OverloadResolutionFailure |
| 49 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Field<HashSet<string>>(view,"_selected").Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 51 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 53 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 55 | Invoke | candidate | OverloadResolutionFailure |
| 55 | new RoutedEventArgs | unresolved | None |
| 55 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | basis.Points.Select(p=>p.Key==seed.Key?p with{Source="IMPORTED",WorkingJudge="ERROR",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,ReferenceValueUnavailableReason="값 없음"}:p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 56 | basis.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 57 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 57 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 59 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Test | candidate | OverloadResolutionFailure |
| 60 | Find<Button> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Invoke | candidate | OverloadResolutionFailure |
| 61 | new RoutedEventArgs | unresolved | None |
| 61 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Invoke | candidate | OverloadResolutionFailure |
| 65 | new RoutedEventArgs | unresolved | None |
| 65 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 66 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 70 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 72 | Invoke | candidate | OverloadResolutionFailure |
| 72 | new RoutedEventArgs | unresolved | None |
| 72 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Render | candidate | OverloadResolutionFailure |
| 73 | theme.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 79 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 79 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Find<CManualInspectionScatterControl> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | fake.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 88 | window.Close | unresolved | None |
| 90 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 92 | files.ToDictionary | candidate | OverloadResolutionFailure |
| 92 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 92 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 92 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 92 | File.ReadAllBytes | unresolved | None |
| 92 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 93 | File.WriteAllText | unresolved | None |
| 93 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 93 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>>(<anonymous type: bool passed,  tests, int failures, Program.Checks checks,  sourceHashes, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 94 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 95 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | try | 예외 처리 범위입니다: try |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 15 | assignment | 값을 대상에 대입합니다: CoordinateSignature="geometry-1" |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 15 | local-declaration | 지역 변수를 선언합니다: var basis=Snapshot(240) with { CoordinateSignature="geometry-1" }; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: basis=Snapshot(240) with { CoordinateSignature="geometry-1" } |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Points.First(p=>!p.IsProxy&&p.WorkingJudge=="OK") |
| 16 | local-declaration | 지역 변수를 선언합니다: var seed=basis.Points.First(p=>!p.IsProxy&&p.WorkingJudge=="OK"); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: seed=basis.Points.First(p=>!p.IsProxy&&p.WorkingJudge=="OK") |
| 17 | local-declaration | 지역 변수를 선언합니다: var cases=new (string Name,CManualInspectionUiPoint Point,bool Copy)[] { ("measured",seed with{ReferenceFinalXUm=12,ReferenceFinalYUm=-3,ReferenceValueKind="MEASURED"},true), ("ng",seed with{WorkingJudge="NG",ReferenceFinalXUm=12, |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: cases=new (string Name,CManualInspectionUiPoint Point,bool Copy)[] { ("measured",seed with{ReferenceFinalXUm=12,ReferenceFinalYUm=-3,ReferenceValueKind="MEASURED"},true), ("ng",seed with{WorkingJudge="NG",ReferenceFinalXUm=12,Refe |
| 19 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 19 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-3 |
| 19 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="MEASURED" |
| 20 | assignment | 값을 대상에 대입합니다: WorkingJudge="NG" |
| 20 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 20 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-3 |
| 20 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="MEASURED" |
| 21 | assignment | 값을 대상에 대입합니다: Source="MANUAL" |
| 21 | assignment | 값을 대상에 대입합니다: IsProxy=true |
| 21 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 21 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-3 |
| 21 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="PROXY" |
| 22 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 22 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 22 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 22 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 22 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 22 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 22 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-3 |
| 22 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="APPLIED_OFFSET" |
| 23 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 23 | assignment | 값을 대상에 대입합니다: CanUseImportedForCorrection=false |
| 23 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 23 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 23 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 23 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="파일 기준 확인 필요" |
| 24 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 24 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 24 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 24 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 24 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 24 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 24 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 24 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="복사할 값 없음" |
| 25 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 25 | assignment | 값을 대상에 대입합니다: Source="OFFSET_INIT" |
| 25 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 25 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 25 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 25 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 25 | assignment | 값을 대상에 대입합니다: BaseXUm=0 |
| 25 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 25 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 25 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 25 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="초기화 · 값 없음" |
| 26 | assignment | 값을 대상에 대입합니다: Source="KEPT" |
| 26 | assignment | 값을 대상에 대입합니다: WorkingJudge="ERROR" |
| 26 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 26 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 26 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 26 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="유효한 값 없음" |
| 27 | assignment | 값을 대상에 대입합니다: WorkingXUm=double.NaN |
| 27 | assignment | 값을 대상에 대입합니다: WorkingYUm=double.PositiveInfinity |
| 27 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 27 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="유효한 값 없음" |
| 28 | assignment | 값을 대상에 대입합니다: IsMasked=true |
| 28 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 28 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-3 |
| 28 | assignment | 값을 대상에 대입합니다: ReferenceValueKind="MEASURED" |
| 29 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=12 |
| 29 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 30 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=double.NaN |
| 30 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=-3 |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(basis) |
| 32 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(basis); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(basis) |
| 33 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 33 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(_,_,_)=>true |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>true} |
| 33 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>true}; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(_,_,_)=>true} |
| 34 | assignment | 값을 대상에 대입합니다: Width=1490 |
| 34 | assignment | 값을 대상에 대입합니다: Height=900 |
| 34 | assignment | 값을 대상에 대입합니다: Content=view |
| 34 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 34 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 34 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 34 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 34 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 34 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=1490,Height=900,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 37 | assignment | 값을 대상에 대입합니다: Find<Expander>("InspectorSection").IsExpanded=true |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Expander>("InspectorSection") |
| 38 | local-declaration | 지역 변수를 선언합니다: var version=basis.Version; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: version=basis.Version |
| 39 | foreach | 컬렉션 요소를 순회합니다: foreach (var item in cases) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Points.Select(p=>p.Key==seed.Key?item.Point:p).ToArray() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Points.Select(p=>p.Key==seed.Key?item.Point:p) |
| 41 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==seed.Key?item.Point:p |
| 41 | local-declaration | 지역 변수를 선언합니다: var points=basis.Points.Select(p=>p.Key==seed.Key?item.Point:p).ToArray(); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: points=basis.Points.Select(p=>p.Key==seed.Key?item.Point:p).ToArray() |
| 42 | assignment | 값을 대상에 대입합니다: Version=++version |
| 42 | assignment | 값을 대상에 대입합니다: Points=points |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version,Points=points}) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([seed.Key],seed.Key)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([seed.Key],seed.Key) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("any_point_reference_button_enabled_"+item.Name,Find<Button>("SetReferenceButton").IsEnabled) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("SetReferenceButton") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("any_point_reference_marker_set_without_backend_"+item.Name,Field<string?>(view,"_representativeKey")==seed.Key&&fake.Calls.Count==0) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_representativeKey") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("reference_copy_value_eligibility_separate_"+item.Name,item.Point.CanCopyAsReference==item.Copy) |
| 48 | if | 조건에 따라 분기합니다: if (!item.Copy) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("unavailable_reference_disables_copy_without_invented_value_"+item.Name,!Find<Button>("CopyReferenceButton").IsEnabled) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("CopyReferenceButton") |
| 50 | if | 조건에 따라 분기합니다: if (item.Name=="masked") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("masked_reference_focus_never_enters_measurement_selection",!Field<HashSet<string>>(view,"_selected").Contains(seed.Key)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view,"_selected").Contains(seed.Key) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view,"_selected") |
| 53 | assignment | 값을 대상에 대입합니다: Version=++version |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version}) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([seed.Key],seed.Key)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([seed.Key],seed.Key) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 56 | assignment | 값을 대상에 대입합니다: Source="IMPORTED" |
| 56 | assignment | 값을 대상에 대입합니다: WorkingJudge="ERROR" |
| 56 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 56 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 56 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 56 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="값 없음" |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Points.Select(p=>p.Key==seed.Key?p with{Source="IMPORTED",WorkingJudge="ERROR",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,ReferenceValueUnavailableReason="값 없음"}:p).ToArray() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: basis.Points.Select(p=>p.Key==seed.Key?p with{Source="IMPORTED",WorkingJudge="ERROR",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,ReferenceValueUnavailableReason="값 없음"}:p) |
| 56 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key==seed.Key?p with{Source="IMPORTED",WorkingJudge="ERROR",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,ReferenceValueUnavailableReason="값 없음"}:p |
| 56 | local-declaration | 지역 변수를 선언합니다: var changed=basis.Points.Select(p=>p.Key==seed.Key?p with{Source="IMPORTED",WorkingJudge="ERROR",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,ReferenceValueUnavailableReason="값 없음"}:p).ToArray(); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: changed=basis.Points.Select(p=>p.Key==seed.Key?p with{Source="IMPORTED",WorkingJudge="ERROR",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=false,ReferenceValueUnavailableReason="값 없음"}:p).ToArray() |
| 57 | assignment | 값을 대상에 대입합니다: Version=++version |
| 57 | assignment | 값을 대상에 대입합니다: Points=changed |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version,Points=changed}) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("representative_marker_survives_source_judge_value_and_validation_changes",Field<string?>(view,"_representativeKey")==seed.Key) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_representativeKey") |
| 59 | assignment | 값을 대상에 대입합니다: Version=++version |
| 59 | assignment | 값을 대상에 대입합니다: Points=changed |
| 59 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 59 | assignment | 값을 대상에 대입합니다: OffsetInitPending=true |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version,Points=changed,IsOffsetEditPending=true,OffsetInitPending=true}) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("representative_marking_allowed_during_unsaved_offset_edit",Find<Button>("SetReferenceButton").IsEnabled) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<Button>("SetReferenceButton") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("representative_marking_never_saves_or_cancels_pending_edit",fake.Calls.Count==0&&fake.Snapshot.IsOffsetEditPending&&Field<string?>(view,"_representativeKey")==seed.Key) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_representativeKey") |
| 63 | assignment | 값을 대상에 대입합니다: Version=++version |
| 63 | assignment | 값을 대상에 대입합니다: CoordinateSignature="geometry-2" |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version,CoordinateSignature="geometry-2"}) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("coordinate_frame_change_clears_old_representative",Field<string?>(view,"_representativeKey") is null) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_representativeKey") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 66 | assignment | 값을 대상에 대입합니다: Version=++version |
| 66 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version,RecipeId="OTHER"}) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("model_change_clears_old_representative",Field<string?>(view,"_representativeKey") is null) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_representativeKey") |
| 68 | foreach | 컬렉션 요소를 순회합니다: foreach (var theme in new[]{"Light","Dark"}) |
| 70 | assignment | 값을 대상에 대입합니다: Version=++version |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources(theme) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version}) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([seed.Key],seed.Key)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([seed.Key],seed.Key) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"representative-any-point-"+theme.ToLowerInvariant()+".png") |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: theme.ToLowerInvariant() |
| 75 | assignment | 값을 대상에 대입합니다: Source="MANUAL_STATE" |
| 75 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 75 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 75 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 75 | local-declaration | 지역 변수를 선언합니다: var cleared=seed with{Source="MANUAL_STATE",WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null, OriginalJudge="OK",OriginalXUm=2,OriginalYUm=-3,BaseXUm=7,BaseYUm=-9,HasAppliedOffset=true, IsProxy=false,IsMeasurementOffsetIn |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: cleared=seed with{Source="MANUAL_STATE",WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null, OriginalJudge="OK",OriginalXUm=2,OriginalYUm=-3,BaseXUm=7,BaseYUm=-9,HasAppliedOffset=true, IsProxy=false,IsMeasurementOffsetInitia |
| 76 | assignment | 값을 대상에 대입합니다: OriginalJudge="OK" |
| 76 | assignment | 값을 대상에 대입합니다: OriginalXUm=2 |
| 76 | assignment | 값을 대상에 대입합니다: OriginalYUm=-3 |
| 76 | assignment | 값을 대상에 대입합니다: BaseXUm=7 |
| 76 | assignment | 값을 대상에 대입합니다: BaseYUm=-9 |
| 76 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 77 | assignment | 값을 대상에 대입합니다: IsProxy=false |
| 77 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 77 | assignment | 값을 대상에 대입합니다: IsMeasurementStateCleared=true |
| 77 | assignment | 값을 대상에 대입합니다: CanCopyReferenceState=true |
| 78 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm=null |
| 78 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm=null |
| 78 | assignment | 값을 대상에 대입합니다: ReferenceValueUnavailableReason="빈 상태" |
| 79 | assignment | 값을 대상에 대입합니다: Version=++version |
| 79 | assignment | 값을 대상에 대입합니다: Points=[cleared] |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(basis with{Version=++version,Points=[cleared]}) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_scatterScope","HEAD") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_scatterHead",0) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Find<CManualInspectionScatterControl>("ScatterPlot") |
| 81 | local-declaration | 지역 변수를 선언합니다: var scatter=Find<CManualInspectionScatterControl>("ScatterPlot"); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: scatter=Find<CManualInspectionScatterControl>("ScatterPlot") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("state_copy_working_scatter_has_no_fabricated_zero_or_old_B_sample",scatter.Metrics.Count==0&&cleared.MeasurementXUm is null&&cleared.MeasurementYUm is null) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","ORIGINAL") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("state_copy_original_scatter_keeps_preserved_raw",scatter.Metrics.Count==1&&scatter.Metrics.MeanX==2&&scatter.Metrics.MeanY==-3) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","WORKING") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("state_copy_offset_scatter_keeps_actual_saved_B",scatter.Metrics.Count==0&&cleared.MeasurementXUm is null) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("state_copy_scatter_projections_do_not_modify_source_state_or_model_values",fake.Snapshot.Points.Single()==cleared&&fake.Calls.Count==0) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Single() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("representative_unexpected_exception",false,error.ToString()) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 90 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 91 | local-declaration | 지역 변수를 선언합니다: var files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"}; |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: files=new[]{"Views/CManualInspectionUiContract.cs","Views/CManualInspectionMapControl.cs","Views/CManualInspectionScatterControl.cs","Views/CManualInspectionView.xaml","Views/CManualInspectionView.xaml.cs"} |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f))) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(Path.Combine(_uiSource,f)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource,f) |
| 92 | local-declaration | 지역 변수를 선언합니다: var hashes=files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: hashes=files.ToDictionary(f=>f,f=>Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(Path.Combine(_uiSource,f)))).ToLowerInvariant()) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-representative-results.json") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-representative-results.json"),JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes, scope="Source-linked real… |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{passed=_failures==0,tests=Checks.Count,failures=_failures,checks=Checks,sourceHashes=hashes, scope="Source-linked real WPF controls; synthetic immutable snapshots and inert controller. No equ… |
| 94 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Representative UI: {Checks.Count-_failures}/{Checks.Count}") |
| 95 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 95 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Representative"]
 N0["L12 try"]
 M -->|포함| N0
 N1["L39 foreach"]
 N0 -->|포함| N1
 N2["L48 if"]
 N1 -->|포함| N2
 N3["L50 if"]
 N1 -->|포함| N3
 N4["L68 foreach"]
 N0 -->|포함| N4
 N5["L90 catch"]
 N0 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Find` · L36–36

[tests/ManualInspection/UiHarness/RepresentativeCases.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | T Find<T>(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | T |
| 소속 타입 | source:tests/ManualInspection/UiHarness/RepresentativeCases.cs:163:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 36 | view.FindName | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/RepresentativeCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
