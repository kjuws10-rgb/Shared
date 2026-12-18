# tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | e4c462555620f38aee98b06eb3c7408c92397f27a4df6d2f8799c3f046ba8466 |
| 파일 분류 | code |
| 원본 크기/행 | 5,961 bytes / 53 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/29cbbcb0a77e59174ab4.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 7–53 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunInitMeasureMonitorChecks | MethodDeclaration | L9–52 | System.Threading.Tasks.Task Program.RunInitMeasureMonitorChecks() |
| Matrix | LocalFunctionStatement | L21–22 | string Matrix(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| Send | LocalFunctionStatement | L34–34 | System.Threading.Tasks.Task Send(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunInitMeasureMonitorChecks` · L9–52

[tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:9–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L9-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunInitMeasureMonitorChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:150:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | Check | candidate | OverloadResolutionFailure |
| 14 | MonitorSta | candidate | OverloadResolutionFailure |
| 18 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 19 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 19 | scale.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 20 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | first.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 20 | first.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 23 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 23 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 24 | old.Rows.Single | unresolved | None |
| 25 | new CsvWriterSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | new ReplacementCsvSeam | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | new CManualInspectionController | resolved | Drilling.UI.Menu.Menus.CManualInspectionController.CManualInspectionController(Drilling.UI.Menu.Menus.IManualInspectionBackend, System.Action<string>?, System.TimeProvider?, System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_LEVEL_SETTINGS>?) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:134 |
| 26 | c.EnsureLoaded | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.EnsureLoaded(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:145 |
| 27 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | f.Recipe.Parameters.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 29 | CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Single | resolved | Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>.Single<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>(System.Func<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT, bool>) |
| 29 | CShotCoordinatePlanBuilder.BuildDesignShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:283 |
| 30 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | initial.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 32 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | initialized.Rows.Where(row=>row.CellId==1).All | unresolved | None |
| 36 | initialized.Rows.Where | unresolved | None |
| 37 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:945 |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | monitor.CoordinateCalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 38 | monitor.CoordinateReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 38 | Equals | resolved | bool object.Equals(object?, object?) |
| 38 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 40 | True | candidate | OverloadResolutionFailure |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 41 | monitor.CoordinateCalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 42 | Send | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 42 | final.Rows.Single | unresolved | None |
| 42 | Matrix | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 43 | True | candidate | OverloadResolutionFailure |
| 44 | True | candidate | OverloadResolutionFailure |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | new CManualInspectionUiOffset | resolved | Drilling.UI.Views.CManualInspectionUiOffset.CManualInspectionUiOffset(double, double) · Drilling.UI/Views/CManualInspectionUiContract.cs:30 |
| 46 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:945 |
| 46 | monitor.CoordinateCalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 46 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | review.Description.Contains | resolved | bool string.Contains(string) |
| 47 | monitor.CoordinateReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 48 | monitor.CoordinateReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 48 | Equals | resolved | bool object.Equals(object?, object?) |
| 48 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | final.Rows.Single | unresolved | None |
| 49 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 49 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | await | 비동기 완료를 기다립니다: await Check("manual_init_fresh_fractional_measure_bulk_refreshes_existing_monitor_same_shot_and_csv_sha",()=>MonitorSta(async()=> { foreach(var scale in new[]{100,50}) { var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]= |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_init_fresh_fractional_measure_bulk_refreshes_existing_monitor_same_shot_and_csv_sha",()=>MonitorSta(async()=> { foreach(var scale in new[]{100,50}) { var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBE… |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async()=> { foreach(var scale in new[]{100,50}) { var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}, settingOverrides:new()… |
| 16 | foreach | 컬렉션 요소를 순회합니다: foreach (var scale in new[]{100,50}) |
| 18 | assignment | 값을 대상에 대입합니다: ["MAX_CELL_NUMBER"]="2" |
| 18 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15" |
| 18 | assignment | 값을 대상에 대입합니다: ["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1" |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"} |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}, settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCultur… |
| 18 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}, settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}) |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(recipeOverrides:new(){["MAX_CELL_NUMBER"]="2",["CELL2_ALIGN_TO_1ST_PIXEL_X"]="15",["CELL2_ALIGN_TO_1ST_PIXEL_Y"]="1"}, settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}) |
| 19 | assignment | 값을 대상에 대입합니다: ["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)} |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scale.ToString(CultureInfo.InvariantCulture) |
| 20 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: first.Points.First(p=>p.CellNo==1&&!p.Masked) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: first.Points.First(p=>p.CellNo==2&&!p.Masked) |
| 20 | local-declaration | 지역 변수를 선언합니다: var first=await f.Backend.LoadAsync(null,default); |
| 20 | local-declaration | 지역 변수를 선언합니다: var p=first.Points.First(p=>p.CellNo==1&&!p.Masked); |
| 20 | local-declaration | 지역 변수를 선언합니다: var other=first.Points.First(p=>p.CellNo==2&&!p.Masked); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: first=await f.Backend.LoadAsync(null,default) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: p=first.Points.First(p=>p.CellNo==1&&!p.Masked) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: other=first.Points.First(p=>p.CellNo==2&&!p.Masked) |
| 23 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 23 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 23 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,Matrix(p),.088001,-.055999){IsDesignCoordinate=true},new(2,Matrix(other),.037123,-.008456){IsDesignCoordinate=true}]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,Matrix(p),.088001,-.055999){IsDesignCoordinate=true},new(2,Matrix(other),.037123,-.008456){IsDesignCoordinate=true}]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,Matrix(p),.088001,-.055999){IsDesignCoordinate=true} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(p) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2,Matrix(other),.037123,-.008456){IsDesignCoordinate=true} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(other) |
| 23 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(1,Matrix(p),.088001,-.055999){IsDesignCoordinate=true},new(2,Matrix(other),.037123,-.008456){IsDesignCoordinate=true}]); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(1,Matrix(p),.088001,-.055999){IsDesignCoordinate=true},new(2,Matrix(other),.037123,-.008456){IsDesignCoordinate=true}]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Rows.Single(row=>row.CellId==2) |
| 24 | local-declaration | 지역 변수를 선언합니다: var oldBytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 24 | local-declaration | 지역 변수를 선언합니다: var outside=old.Rows.Single(row=>row.CellId==2); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: oldBytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: outside=old.Rows.Single(row=>row.CellId==2) |
| 25 | assignment | 값을 대상에 대입합니다: backend.Responses[p.Key]=("OK",1.234,-2.346) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CsvWriterSeam(f) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReplacementCsvSeam(f,writer) |
| 25 | local-declaration | 지역 변수를 선언합니다: var writer=new CsvWriterSeam(f); |
| 25 | local-declaration | 지역 변수를 선언합니다: var backend=new ReplacementCsvSeam(f,writer); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: writer=new CsvWriterSeam(f) |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: backend=new ReplacementCsvSeam(f,writer) |
| 26 | await | 비동기 완료를 기다립니다: await c.EnsureLoaded() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionController(backend) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.EnsureLoaded() |
| 26 | local-declaration | 지역 변수를 선언합니다: var c=new CManualInspectionController(backend); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: c=new CManualInspectionController(backend) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Recipe.Parameters.ToDictionary(row=>row.Key,row=>row.Value,StringComparer.OrdinalIgnoreCase) |
| 27 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 27 | local-declaration | 지역 변수를 선언합니다: var parameters=f.Recipe.Parameters.ToDictionary(row=>row.Key,row=>row.Value,StringComparer.OrdinalIgnoreCase); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: parameters=f.Recipe.Parameters.ToDictionary(row=>row.Key,row=>row.Value,StringComparer.OrdinalIgnoreCase) |
| 28 | assignment | 값을 대상에 대입합니다: parameters[setting.Key]=setting.Value |
| 28 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in f.SettingRows) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Single(shot=>shot.CellNo==1&&shot.CellShotNo==p.ShotNo) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(parameters) |
| 29 | local-declaration | 지역 변수를 선언합니다: var shot=CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Single(shot=>shot.CellNo==1&&shot.CellShotNo==p.ShotNo); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: shot=CShotCoordinatePlanBuilder.BuildDesignShots(parameters).Single(shot=>shot.CellNo==1&&shot.CellShotNo==p.ShotNo) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedShotKey",shot.ShotKey) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedCellNo",1) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateBasis","DESIGN") |
| 31 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(initial.CalculationRows.Single(row=>row.Key=="REVIEW"),.088001*scale/100,-.055999*scale/100) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.CalculationRows.Single(row=>row.Key=="REVIEW") |
| 31 | local-declaration | 지역 변수를 선언합니다: var initial=await BuildMonitorConsistencyData(monitor); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: initial=await BuildMonitorConsistencyData(monitor) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 32 | local-declaration | 지역 변수를 선언합니다: var chosen=GetDisplay(monitor,"_coordinateSelectedShotKey"); |
| 32 | local-declaration | 지역 변수를 선언합니다: var refreshes=0; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: chosen=GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: refreshes=0 |
| 33 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_refreshCurrentScreen",(Func<Task>)(async()=>{refreshes++;await BuildMonitorConsistencyData(monitor);})) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 35 | await | 비동기 완료를 기다립니다: await Send(EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 35 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(EN_MANUAL_INSPECTION_UI_ACTION.InitializeOffsets) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 35 | local-declaration | 지역 변수를 선언합니다: var initialized=await f.Offsets.LoadLatest("QA"); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: initialized=await f.Offsets.LoadLatest("QA") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==1&&initialized.FilePath!=old.FilePath&&initialized.Rows.Where(row=>row.CellId==1).All(row=>row.IsMeasurementOffsetInitialized&&row.ReviewOffsetX==0&&row.ReviewOffsetY==0)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Rows.Where(row=>row.CellId==1).All(row=>row.IsMeasurementOffsetInitialized&&row.ReviewOffsetX==0&&row.ReviewOffsetY==0) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initialized.Rows.Where(row=>row.CellId==1) |
| 37 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateCalculationRows.Single(row=>row.Key=="REVIEW") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(refreshes==1&&monitor.CoordinateCalculationRows.Single(row=>row.Key=="REVIEW").X=="—" &&monitor.CoordinateReviewSavedInfoToolTip.Contains(initialized.ContentSha256)&&Equals(chosen,GetDisplay(monitor,"_coordinateSele… |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains(initialized.ContentSha256) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(chosen,GetDisplay(monitor,"_coordinateSelectedShotKey")) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 39 | await | 비동기 완료를 기다립니다: await Send(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[p.Key]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure,[p.Key]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(point=>point.Key==p.Key) |
| 39 | local-declaration | 지역 변수를 선언합니다: var measured=c.Snapshot.Points.Single(point=>point.Key==p.Key); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: measured=c.Snapshot.Points.Single(point=>point.Key==p.Key) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(measured.BaseXUm==0&&measured.BaseYUm==0&&measured.MeasurementXUm==1.234&&measured.MeasurementYUm==-2.346&&measured.OriginalXUm==1.234&&!measured.IsMeasurementOffsetInitialized&&writer.SuccessfulSaves==1) |
| 41 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==initialized.FilePath&&monitor.CoordinateCalculationRows.Single(row=>row.Key=="REVIEW").X=="—") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateCalculationRows.Single(row=>row.Key=="REVIEW") |
| 42 | await | 비동기 완료를 기다립니다: await Send(EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 42 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Send(EN_MANUAL_INSPECTION_UI_ACTION.BulkApply) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Rows.Single(row=>row.CellId==1&&row.ShotId==Matrix(p)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Matrix(p) |
| 42 | local-declaration | 지역 변수를 선언합니다: var final=await f.Offsets.LoadLatest("QA"); |
| 42 | local-declaration | 지역 변수를 선언합니다: var stored=final.Rows.Single(row=>row.CellId==1&&row.ShotId==Matrix(p)); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: final=await f.Offsets.LoadLatest("QA") |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: stored=final.Rows.Single(row=>row.CellId==1&&row.ShotId==Matrix(p)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(point=>point.Key==p.Key) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(writer.SuccessfulSaves==2&&final.FilePath!=initialized.FilePath&&stored.IsDesignCoordinate&&!stored.IsMeasurementOffsetInitialized) |
| 43 | local-declaration | 지역 변수를 선언합니다: var after=c.Snapshot.Points.Single(point=>point.Key==p.Key); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: after=c.Snapshot.Points.Single(point=>point.Key==p.Key) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(stored.ReviewOffsetX==.001234&&stored.ReviewOffsetY==-.002346&&after.BaseXUm==1.234&&after.BaseYUm==-2.346&&after.MeasurementXUm==1.234&&after.OriginalXUm==1.234) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.LastSaveVerificationCode=="VERIFIED"&&c.Snapshot.FinalOffsetContentSha256==final.ContentSha256&&c.Snapshot.FinalOffsetPoints[p.Key]==new CManualInspectionUiOffset(1.234,-2.346)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiOffset(1.234,-2.346) |
| 46 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateCalculationRows.Single(row=>row.Key=="REVIEW") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(review,.001234*scale/100,-.002346*scale/100) |
| 46 | local-declaration | 지역 변수를 선언합니다: var review=monitor.CoordinateCalculationRows.Single(row=>row.Key=="REVIEW"); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: review=monitor.CoordinateCalculationRows.Single(row=>row.Key=="REVIEW") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: review.Description.Contains(scale+"%") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains(final.ContentSha256) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(refreshes==2&&review.Unit=="mm"&&review.Description.Contains(scale+"%")&&monitor.CoordinateReviewSavedInfoToolTip.Contains(final.ContentSha256) &&monitor.CoordinateReviewSavedInfoToolTip.Contains(final.FilePath)&&Eq… |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains(final.FilePath) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(chosen,GetDisplay(monitor,"_coordinateSelectedShotKey")) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedCellNo") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.Rows.Single(row=>row.CellId==2)==outside&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes)&&writer.DeviceCalls==0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.Rows.Single(row=>row.CellId==2) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(oldBytes) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunInitMeasureMonitorChecks"]
 N0["L16 foreach"]
 M -->|포함| N0
 N1["L28 foreach"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Matrix` · L21–22

[tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:21–22](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L21-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Matrix(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:150:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 22 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single(q=>q.CellNo==point.CellNo&&q.ShotNo==point.ShotNo) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,point.BeamNo) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(point.ShotNo,q.PixelCountX) |
| 22 | local-declaration | 지역 변수를 선언합니다: var q=f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single(q=>q.CellNo==point.CellNo&&q.ShotNo==point.ShotNo); |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return CReviewShotNameFormatter.ToMatrixName(point.ShotNo,q.PixelCountX); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: q=f.Review.CreateAllPlan(f.Recipe,point.BeamNo).Points.Single(q=>q.CellNo==point.CellNo&&q.ShotNo==point.ShotNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Send` · L34–34

[tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Send(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs:150:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | c.ExecuteAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionController.cs:426 |
| 34 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:292 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | assignment | 값을 대상에 대입합니다: ExpectedVersion=c.Snapshot.Version |
| 34 | assignment | 값을 대상에 대입합니다: Keys=keys??[] |
| 34 | assignment | 값을 대상에 대입합니다: CurrentCellNo=1 |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.ExecuteAsync(action,new(){ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1}) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){ExpectedVersion=c.Snapshot.Version,Keys=keys??[],CurrentCellNo=1} |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/InitMeasureMonitorCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
