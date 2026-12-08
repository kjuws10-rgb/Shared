# tests/ManualInspection/UiHarness/OffsetInitCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | a0c9c09338abe75404ff3b53f224721aa89e3f67c74fd18837f61c4eaaa5df99 |
| 파일 분류 | code |
| 원본 크기/행 | 6,101 bytes / 59 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/OffsetInitCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/52ff54824534dd8e53e4.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–59 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| OffsetInit | MethodDeclaration | L10–37 | int Program.OffsetInit() |
| RunCumulativeScatterChecks | MethodDeclaration | L39–56 | void Program.RunCumulativeScatterChecks() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `OffsetInit` · L10–37

[tests/ManualInspection/UiHarness/OffsetInitCases.cs:10–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L10-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.OffsetInit() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/OffsetInitCases.cs:163:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | ReplacementUiState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 14 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 14 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | view.FindName | unresolved | None |
| 18 | init.RaiseEvent | unresolved | None |
| 18 | new RoutedEventArgs | unresolved | None |
| 18 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | new[]{"InitScopeCombo","InitCellCombo","InitHeadCombo","ApplyButton"}.All | candidate | OverloadResolutionFailure |
| 20 | view.FindName | unresolved | None |
| 21 | CManualInspectionView.DescribeAction | resolved | string Drilling.UI.Views.CManualInspectionView.DescribeAction(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1109 |
| 22 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | new[]{"하드웨어","Default","First","Distortion"}.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 22 | explain.Contains | resolved | bool string.Contains(string) |
| 22 | explain.Contains | resolved | bool string.Contains(string) |
| 23 | state.Points.Select(point=>point.CellNo==1?point with{WorkingXUm=null,WorkingYUm=null,WorkingJudge="UNMEASURED",IsMeasurementOffsetInitialized=true}:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 23 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 23 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 23 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | pending.Points.Where(point=>point.CellNo==1).All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 24 | pending.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 24 | CManualInspectionDrawing.Level | resolved | int Drilling.UI.Views.CManualInspectionDrawing.Level(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1881 |
| 25 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | pending.Points.Where(point=>point.CellNo!=1).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.SequenceEqual<Drilling.UI.Views.CManualInspectionUiPoint>(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>) |
| 25 | pending.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 25 | state.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Where<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 26 | Test | candidate | OverloadResolutionFailure |
| 26 | .ToString | unresolved | None |
| 26 | init.Content.ToString()!.Contains | unresolved | None |
| 26 | init.Content.ToString | unresolved | None |
| 26 | view.FindName | unresolved | None |
| 27 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.Move,new CManualInspectionUiRequest{ExpectedVersion=801,Keys=[state.Points[0].Key]})!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 27 | ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.Move,new CManualInspectionUiRequest{ExpectedVersion=801,Keys=[state.Points[0].Key]})!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 27 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | new CManualInspectionUiRequest | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |
| 28 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | init.RaiseEvent | unresolved | None |
| 29 | new RoutedEventArgs | unresolved | None |
| 29 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 30 | ((Button)view.FindName("BulkApplyButton")).RaiseEvent | unresolved | None |
| 30 | view.FindName | unresolved | None |
| 30 | new RoutedEventArgs | unresolved | None |
| 30 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 30 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 31 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 31 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Test | candidate | OverloadResolutionFailure |
| 32 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Test | candidate | OverloadResolutionFailure |
| 33 | host.Close | unresolved | None |
| 33 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | RunCumulativeScatterChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 36 | ReplacementReport | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | try | 예외 처리 범위입니다: try |
| 14 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementUiState() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view,1120,560) |
| 14 | local-declaration | 지역 변수를 선언합니다: var state=ReplacementUiState(); |
| 14 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 14 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 14 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view,1120,560); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: state=ReplacementUiState() |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view,1120,560) |
| 15 | try | 예외 처리 범위입니다: try |
| 17 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>{popups++;return true;} |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",1) |
| 17 | local-declaration | 지역 변수를 선언합니다: var popups=0; |
| 17 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: popups=0 |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("OffsetInitButton") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: init.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 18 | local-declaration | 지역 변수를 선언합니다: var init=(Button)view.FindName("OffsetInitButton"); |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: init=(Button)view.FindName("OffsetInitButton") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_current_cell_request_is_explicit_and_immediate",fake.Calls.Count==1&&popups==0&&fake.Calls[0].Request.CurrentCellNo==1&&fake.Calls[0].Request.OffsetInitCellNo==1&&fake.Calls[0].Request.OffsetInitScope==… |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_no_head_or_whole_model_controls",new[]{"InitScopeCombo","InitCellCombo","InitHeadCombo","ApplyButton"}.All(name=>view.FindName(name)is null)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"InitScopeCombo","InitCellCombo","InitHeadCombo","ApplyButton"}.All(name=>view.FindName(name)is null) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(name) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,state,0) |
| 21 | local-declaration | 지역 변수를 선언합니다: var explain=CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,state,0); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: explain=CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets,state,0) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_protected_offset_families_are_explicit",new[]{"하드웨어","Default","First","Distortion"}.All(explain.Contains)&&explain.Contains("다른 Cell")&&explain.Contains("값 없음")) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"하드웨어","Default","First","Distortion"}.All(explain.Contains) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: explain.Contains("다른 Cell") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: explain.Contains("값 없음") |
| 23 | assignment | 값을 대상에 대입합니다: Version=801 |
| 23 | assignment | 값을 대상에 대입합니다: IsOffsetEditPending=true |
| 23 | assignment | 값을 대상에 대입합니다: OffsetInitPending=true |
| 23 | assignment | 값을 대상에 대입합니다: PendingOffsetCellNo=1 |
| 23 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select(point=>point.CellNo==1?point with{WorkingXUm=null,WorkingYUm=null,WorkingJudge="UNMEASURED",IsMeasurementOffsetInitialized=true}:point).ToArray() |
| 23 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 23 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 23 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 23 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point.CellNo==1?point with{WorkingXUm=null,WorkingYUm=null,WorkingJudge="UNMEASURED",IsMeasurementOffsetInitialized=true}:point).ToArray() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select(point=>point.CellNo==1?point with{WorkingXUm=null,WorkingYUm=null,WorkingJudge="UNMEASURED",IsMeasurementOffsetInitialized=true}:point) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(pending) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 23 | conditional-expression | 조건에 따라 결과식을 선택합니다: point.CellNo==1?point with{WorkingXUm=null,WorkingYUm=null,WorkingJudge="UNMEASURED",IsMeasurementOffsetInitialized=true}:point |
| 23 | local-declaration | 지역 변수를 선언합니다: var pending=state with{Version=801,IsOffsetEditPending=true,OffsetInitPending=true,PendingOffsetCellNo=1,Points=state.Points.Select(point=>point.CellNo==1?point with{WorkingXUm=null,WorkingYUm=null,WorkingJudge="UNMEASURED",IsMeas |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: pending=state with{Version=801,IsOffsetEditPending=true,OffsetInitPending=true,PendingOffsetCellNo=1,Points=state.Points.Select(point=>point.CellNo==1?point with{WorkingXUm=null,WorkingYUm=null,WorkingJudge="UNMEASURED",IsMeasurem |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_staged_points_are_empty_not_precision_zero",pending.Points.Where(point=>point.CellNo==1).All(point=>!point.HasMeasurementHistory&&point.MeasurementXUm is null&&CManualInspectionDrawing.Level(point,pendi… |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pending.Points.Where(point=>point.CellNo==1).All(point=>!point.HasMeasurementHistory&&point.MeasurementXUm is null&&CManualInspectionDrawing.Level(point,pending)==-1) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pending.Points.Where(point=>point.CellNo==1) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.Level(point,pending) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_other_cell_measurements_remain_unchanged",pending.Points.Where(point=>point.CellNo!=1).SequenceEqual(state.Points.Where(point=>point.CellNo!=1))) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pending.Points.Where(point=>point.CellNo!=1).SequenceEqual(state.Points.Where(point=>point.CellNo!=1)) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pending.Points.Where(point=>point.CellNo!=1) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Where(point=>point.CellNo!=1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_pending_reuses_init_button_as_cancel",init.Tag?.ToString()=="CancelOffsetEdit"&&init.Content.ToString()!.Contains("취소")&&((Button)view.FindName("BulkApplyButton")).IsEnabled) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: init.Content.ToString()!.Contains("취소") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: init.Content.ToString() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 27 | assignment | 값을 대상에 대입합니다: ExpectedVersion=801 |
| 27 | assignment | 값을 대상에 대입합니다: Keys=[state.Points[0].Key] |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.Move,new CManualInspectionUiRequest{ExpectedVersion=801,Keys=[state.Points[0].Key]})!).GetAwaiter().GetResult() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.Move,new CManualInspectionUiRequest{ExpectedVersion=801,Keys=[state.Points[0].Key]})!).GetAwaiter() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Execute",EN_MANUAL_INSPECTION_UI_ACTION.Move,new CManualInspectionUiRequest{ExpectedVersion=801,Keys=[state.Points[0].Key]}) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiRequest{ExpectedVersion=801,Keys=[state.Points[0].Key]} |
| 27 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_pending_blocks_moving_plan",fake.Calls.Count==before) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: init.RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_cancel_does_not_save_or_confirm",fake.Calls.Count==before+1&&fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.CancelOffsetEdit&&popups==0&&fake.Snapshot.FinalOffsetRevisionId==state.FinalOffsetR… |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("BulkApplyButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("BulkApplyButton") |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_single_bulk_saves_staged_current_cell",fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.BulkApply&&fake.Calls.Last().Request.CurrentCellNo==1&&popups==1) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 31 | assignment | 값을 대상에 대입합니다: Version=802 |
| 31 | assignment | 값을 대상에 대입합니다: IsReadOnly=true |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(state with{Version=802,IsReadOnly=true}) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_legacy_readonly_flag_does_not_disable_current_cell_init",init.IsEnabled) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetMapCellScope",0) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_overview_disables_scope_ambiguous_init",!init.IsEnabled) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 33 | finally | 종료 정리 구간입니다: finally |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCumulativeScatterChecks() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("offset_init_unexpected_exception",false,error.ToString()) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 35 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementReport("offset-init") |
| 36 | return | 호출자에게 값 또는 제어를 반환합니다: return ReplacementReport("offset-init"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OffsetInit"]
 N0["L12 try"]
 M -->|포함| N0
 N1["L15 try"]
 N0 -->|포함| N1
 N2["L33 finally"]
 N1 -->|포함| N2
 N3["L35 catch"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunCumulativeScatterChecks` · L39–56

[tests/ManualInspection/UiHarness/OffsetInitCases.cs:39–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L39-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunCumulativeScatterChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/OffsetInitCases.cs:163:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 41 | ReplacementUiState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | state.Points.Select((point,i)=>i==0?savedOnly:point).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 42 | state.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 42 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 43 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 43 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 43 | HostRepresentativeView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | view.FindName | unresolved | None |
| 47 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | plot.Metrics.ValidPoints.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 48 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 49 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | plot.SetFixedHalfRange | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.SetFixedHalfRange(double) · Drilling.UI/Views/CManualInspectionScatterControl.cs:184 |
| 52 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | plot.ResetView | resolved | void Drilling.UI.Views.CManualInspectionScatterControl.ResetView() · Drilling.UI/Views/CManualInspectionScatterControl.cs:203 |
| 52 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | SelectViewChoice | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | plot.Metrics.ValidPoints.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Any<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 54 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>>(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiPoint>, System.Text.Json.JsonSerializerOptions?) |
| 55 | host.Close | unresolved | None |
| 55 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 41 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 41 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 41 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 41 | assignment | 값을 대상에 대입합니다: BaseXUm=999 |
| 41 | assignment | 값을 대상에 대입합니다: BaseYUm=-999 |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementUiState() |
| 41 | local-declaration | 지역 변수를 선언합니다: var state=ReplacementUiState(); |
| 41 | local-declaration | 지역 변수를 선언합니다: var savedOnly=state.Points[0] with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=999,BaseYUm=-999}; |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: state=ReplacementUiState() |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: savedOnly=state.Points[0] with{WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null,HasAppliedOffset=true,BaseXUm=999,BaseYUm=-999} |
| 42 | assignment | 값을 대상에 대입합니다: state=state with{Points=state.Points.Select((point,i)=>i==0?savedOnly:point).ToArray()} |
| 42 | assignment | 값을 대상에 대입합니다: Points=state.Points.Select((point,i)=>i==0?savedOnly:point).ToArray() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point,i)=>i==0?savedOnly:point).ToArray() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: state.Points.Select((point,i)=>i==0?savedOnly:point) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(state.Points) |
| 42 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==0?savedOnly:point |
| 42 | local-declaration | 지역 변수를 선언합니다: var raw=JsonSerializer.Serialize(state.Points); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: raw=JsonSerializer.Serialize(state.Points) |
| 43 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(state) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake} |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HostRepresentativeView(view) |
| 43 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(state); |
| 43 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake}; |
| 43 | local-declaration | 지역 변수를 선언합니다: var host=HostRepresentativeView(view); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(state) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake} |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: host=HostRepresentativeView(view) |
| 44 | try | 예외 처리 범위입니다: try |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 46 | local-declaration | 지역 변수를 선언합니다: var plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: plot=(CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_working_excludes_saved_B_only_history",plot.Metrics.Count==3&&!plot.Metrics.ValidPoints.Any(point=>point.Key==savedOnly.Key)&&plot.DataKind=="WORKING") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plot.Metrics.ValidPoints.Any(point=>point.Key==savedOnly.Key) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_auto_scale_uses_current_error_not_large_saved_B",plot.MaxXUm<999&&plot.MaxYUm<999) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_scatterScope","CELLS") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_scatterFollowSelection",true) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([state.Points[1].Key,state.Points[2].Key],state.Points[2].Key)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([state.Points[1].Key,state.Points[2].Key],state.Points[2].Key) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_selected_cells_use_complete_current_populations",plot.Metrics.Total==4&&plot.Metrics.Count==3) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_judge","NG") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_query","no-match") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_current_population_independent_of_map_filter",plot.Metrics.Count==3) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plot.SetFixedHalfRange(10) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_fixed_range_does_not_change_population",!plot.IsAutoScale&&plot.Metrics.Count==3&&plot.MaxXUm==10) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plot.ResetView() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_fit_returns_to_auto_without_B_fallback",plot.IsAutoScale&&plot.MaxXUm<999) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectViewChoice(view,"ScatterDataCombo","ORIGINAL") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_original_preserves_camera_raw_for_saved_only_point",plot.Metrics.Count==4&&plot.Metrics.ValidPoints.Any(point=>point.Key==savedOnly.Key)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plot.Metrics.ValidPoints.Any(point=>point.Key==savedOnly.Key) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_population_changes_never_modify_raw_or_offset",raw==JsonSerializer.Serialize(fake.Snapshot.Points)&&fake.Calls.Count==0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(fake.Snapshot.Points) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: host.Close() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 55 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCumulativeScatterChecks"]
 N0["L44 try"]
 M -->|포함| N0
 N1["L55 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/OffsetInitCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
