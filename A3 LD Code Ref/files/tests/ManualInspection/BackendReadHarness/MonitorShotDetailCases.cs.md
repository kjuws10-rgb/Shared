# tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 34be9c8e3c3fdc6359c67789706b90f52a6926a76422da6a8aad08f253c2cd39 |
| 파일 분류 | code |
| 원본 크기/행 | 10,569 bytes / 145 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/d47078a9c40bdcf303d5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–145 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunMonitorShotDetailChecks | MethodDeclaration | L11–108 | System.Threading.Tasks.Task Program.RunMonitorShotDetailChecks() |
| ShotDetailMonitor | MethodDeclaration | L109–124 | Drilling.UI.Menu.Menus.CMenuMonitor Program.ShotDetailMonitor(Program.Fixture) |
| BuildActualShotDetail | MethodDeclaration | L125–131 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VIEWER_DATA> Program.BuildActualShotDetail(Drilling.UI.Menu.Menus.CMenuMonitor) |
| NearReview | MethodDeclaration | L132–133 | void Program.NearReview(Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, double, double) |
| MonitorSta | MethodDeclaration | L134–144 | System.Threading.Tasks.Task Program.MonitorSta(System.Func<System.Threading.Tasks.Task>) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunMonitorShotDetailChecks` · L11–108

[tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:11–108](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs#L11-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunMonitorShotDetailChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:208:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Check | candidate | OverloadResolutionFailure |
| 13 | MonitorSta | candidate | OverloadResolutionFailure |
| 17 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 19 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 19 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 28 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | row.Description.Contains | resolved | bool string.Contains(string) |
| 29 | row.Description.Contains | resolved | bool string.Contains(string) |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | monitor.CoordinateCalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 33 | data.ValueRows.Where(r=>r.Key is "CALC_DESIGN_X" or "CALC_DESIGN_Y").ToArray | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>.ToArray<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>() |
| 33 | data.ValueRows.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>.Where<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW, bool>) |
| 35 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | selected.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>.Any<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW, bool>) |
| 36 | selected.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>.Any<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VALUE_ROW, bool>) |
| 41 | Check | candidate | OverloadResolutionFailure |
| 41 | MonitorSta | candidate | OverloadResolutionFailure |
| 43 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | empty.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 45 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 46 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 47 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | monitor.CoordinateCalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 49 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 50 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:898 |
| 51 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | monitor.CoordinateCalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | Equals | resolved | bool object.Equals(object?, object?) |
| 52 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 55 | Check | candidate | OverloadResolutionFailure |
| 55 | MonitorSta | candidate | OverloadResolutionFailure |
| 59 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 59 | scale.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 60 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 60 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 62 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | row.Description.Contains | resolved | bool string.Contains(string) |
| 63 | row.Description.Contains | resolved | bool string.Contains(string) |
| 64 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 64 | True | candidate | OverloadResolutionFailure |
| 64 | stored.Rows.Single | unresolved | None |
| 67 | Check | candidate | OverloadResolutionFailure |
| 67 | MonitorSta | candidate | OverloadResolutionFailure |
| 69 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | none.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 71 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 71 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | measured.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 73 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 73 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | init.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | row.Description.Contains | resolved | bool string.Contains(string) |
| 77 | Check | candidate | OverloadResolutionFailure |
| 77 | MonitorSta | candidate | OverloadResolutionFailure |
| 79 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 79 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 81 | True | candidate | OverloadResolutionFailure |
| 83 | Check | candidate | OverloadResolutionFailure |
| 83 | MonitorSta | candidate | OverloadResolutionFailure |
| 85 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 86 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 87 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 87 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 89 | True | candidate | OverloadResolutionFailure |
| 89 | f.Recipe.Parameters.Single | resolved | Drilling.Common.Managers.ST_RECIPE_PARAMETER System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Single<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, bool>) |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | f.SettingRows.Single | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.Single<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Func<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, bool>) |
| 92 | Check | candidate | OverloadResolutionFailure |
| 92 | MonitorSta | candidate | OverloadResolutionFailure |
| 94 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 97 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 101 | Check | candidate | OverloadResolutionFailure |
| 101 | MonitorSta | candidate | OverloadResolutionFailure |
| 103 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 104 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 104 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | BuildActualShotDetail | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 106 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | True | candidate | OverloadResolutionFailure |
| 106 | row.Description.Contains | resolved | bool string.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | await | 비동기 완료를 기다립니다: await Check("monitor_actual_shot_detail_saved_design_offsets_match_each_basis_and_head_transform", () => MonitorSta(async () => { foreach (var flipped in new[] { false, true }) { var f = new Fixture(settingOverrides: new() { ["H01 |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_actual_shot_detail_saved_design_offsets_match_each_basis_and_head_transform", () => MonitorSta(async () => { foreach (var flipped in new[] { false, true }) { var f = new Fixture(settingOverrides: new() { [… |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { foreach (var flipped in new[] { false, true }) { var f = new Fixture(settingOverrides: new() { ["H01_SCANNER_XY_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_X_FLIP"] = flipped ? "ON" : "OFF", [… |
| 15 | foreach | 컬렉션 요소를 순회합니다: foreach (var flipped in new[] { false, true }) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides: new() { ["H01_SCANNER_XY_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_X_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_Y_FLIP"] = "OFF" }) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { ["H01_SCANNER_XY_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_X_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_Y_FLIP"] = "OFF" } |
| 17 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(settingOverrides: new() { ["H01_SCANNER_XY_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_X_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_Y_FLIP"] = "OFF" }); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture(settingOverrides: new() { ["H01_SCANNER_XY_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_X_FLIP"] = flipped ? "ON" : "OFF", ["H01_SCANNER_Y_FLIP"] = "OFF" }) |
| 18 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_XY_FLIP"] = flipped ? "ON" : "OFF" |
| 18 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_X_FLIP"] = flipped ? "ON" : "OFF" |
| 18 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_Y_FLIP"] = "OFF" |
| 18 | conditional-expression | 조건에 따라 결과식을 선택합니다: flipped ? "ON" : "OFF" |
| 18 | conditional-expression | 조건에 따라 결과식을 선택합니다: flipped ? "ON" : "OFF" |
| 19 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 19 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA", [new(1,"A1",.012,-.023) { IsDesignCoordinate=true }]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA", [new(1,"A1",.012,-.023) { IsDesignCoordinate=true }]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023) { IsDesignCoordinate=true } |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 20 | local-declaration | 지역 변수를 선언합니다: var monitor = ShotDetailMonitor(f); |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: monitor = ShotDetailMonitor(f) |
| 21 | foreach | 컬렉션 요소를 순회합니다: foreach (var basis in new[] { "DESIGN", "SCANNER", "STAGE", "REVIEW_CAMERA" }) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateBasis",basis) |
| 24 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(monitor) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(monitor) |
| 24 | local-declaration | 지역 변수를 선언합니다: var data = await BuildActualShotDetail(monitor); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: data = await BuildActualShotDetail(monitor) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 25 | local-declaration | 지역 변수를 선언합니다: var row = data.CalculationRows.Single(r=>r.Key=="REVIEW"); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: row = data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: flipped ? (-.023,.012) : (.012,.023) |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: basis=="SCANNER" ? flipped ? (-.023,.012) : (.012,.023) : basis=="REVIEW_CAMERA" ? (.012,.023) : (.012,-.023) |
| 26 | local-declaration | 지역 변수를 선언합니다: var expected = basis=="SCANNER" ? flipped ? (-.023,.012) : (.012,.023) : basis=="REVIEW_CAMERA" ? (.012,.023) : (.012,-.023); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: expected = basis=="SCANNER" ? flipped ? (-.023,.012) : (.012,.023) : basis=="REVIEW_CAMERA" ? (.012,.023) : (.012,-.023) |
| 27 | conditional-expression | 조건에 따라 결과식을 선택합니다: basis=="REVIEW_CAMERA" ? (.012,.023) : (.012,-.023) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(row,expected.Item1,expected.Item2) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.Unit=="mm" && row.Description.Contains("DESIGN") && row.Description.Contains("100%")) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Description.Contains("DESIGN") |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Description.Contains("100%") |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW")==row) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW") |
| 31 | if | 조건에 따라 분기합니다: if (basis=="DESIGN") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ValueRows.Where(r=>r.Key is "CALC_DESIGN_X" or "CALC_DESIGN_Y").ToArray() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ValueRows.Where(r=>r.Key is "CALC_DESIGN_X" or "CALC_DESIGN_Y") |
| 33 | local-declaration | 지역 변수를 선언합니다: var selected = data.ValueRows.Where(r=>r.Key is "CALC_DESIGN_X" or "CALC_DESIGN_Y").ToArray(); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: selected = data.ValueRows.Where(r=>r.Key is "CALC_DESIGN_X" or "CALC_DESIGN_Y").ToArray() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="RESULT") |
| 35 | local-declaration | 지역 변수를 선언합니다: var result=data.CalculationRows.Single(r=>r.Key=="RESULT"); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: result=data.CalculationRows.Single(r=>r.Key=="RESULT") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(selected.Any(r=>r.Value==result.X) && selected.Any(r=>r.Value==result.Y)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Any(r=>r.Value==result.X) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Any(r=>r.Value==result.Y) |
| 41 | await | 비동기 완료를 기다립니다: await Check("monitor_actual_saved_offset_refresh_rebuilds_selected_shot_without_reselection", () => MonitorSta(async () => { var f=new Fixture(); var monitor=ShotDetailMonitor(f); var empty=await BuildActualShotDetail(monitor);Tru |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_actual_saved_offset_refresh_rebuilds_selected_shot_without_reselection", () => MonitorSta(async () => { var f=new Fixture(); var monitor=ShotDetailMonitor(f); var empty=await BuildActualShotDetail(monitor)… |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture(); var monitor=ShotDetailMonitor(f); var empty=await BuildActualShotDetail(monitor);True(empty.CalculationRows.Single(r=>r.Key=="REVIEW").X=="—"); SetDisplay(monitor,"_refreshCu… |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 43 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 43 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 44 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(monitor) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(monitor) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(empty.CalculationRows.Single(r=>r.Key=="REVIEW").X=="—") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: empty.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 44 | local-declaration | 지역 변수를 선언합니다: var empty=await BuildActualShotDetail(monitor); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: empty=await BuildActualShotDetail(monitor) |
| 45 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(monitor) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_refreshCurrentScreen",(Func<Task>)(async()=>{await BuildActualShotDetail(monitor);})) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(monitor) |
| 46 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 46 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.015,-.027){IsDesignCoordinate=true}]) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.015,-.027){IsDesignCoordinate=true}]) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.015,-.027){IsDesignCoordinate=true} |
| 47 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW"),.015,-.027) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW") |
| 48 | local-declaration | 지역 변수를 선언합니다: var saved=monitor.CoordinateCalculationRows; |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: saved=monitor.CoordinateCalculationRows |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 49 | local-declaration | 지역 변수를 선언합니다: var shot=GetDisplay(monitor,"_coordinateSelectedShotKey"); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: shot=GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 50 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 50 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.031,.042){IsDesignCoordinate=true}]) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.031,.042){IsDesignCoordinate=true}]) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.031,.042){IsDesignCoordinate=true} |
| 51 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW"),.031,.042) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Equals(shot,GetDisplay(monitor,"_coordinateSelectedShotKey"))) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(shot,GetDisplay(monitor,"_coordinateSelectedShotKey")) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!ReferenceEquals(saved,monitor.CoordinateCalculationRows)) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(saved,monitor.CoordinateCalculationRows) |
| 55 | await | 비동기 완료를 기다립니다: await Check("monitor_review_scale_zero_hundred_twohundred_preserves_saved_value_and_shows_contribution", () => MonitorSta(async () => { foreach(var scale in new[]{0,100,200}) { var f=new Fixture(settingOverrides:new(){["REVIEW_OFF |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_review_scale_zero_hundred_twohundred_preserves_saved_value_and_shows_contribution", () => MonitorSta(async () => { foreach(var scale in new[]{0,100,200}) { var f=new Fixture(settingOverrides:new(){["REVIEW… |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { foreach(var scale in new[]{0,100,200}) { var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}); await f.Offsets.SaveNew("QA",[new(1,"A1",… |
| 57 | foreach | 컬렉션 요소를 순회합니다: foreach (var scale in new[]{0,100,200}) |
| 59 | assignment | 값을 대상에 대입합니다: ["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scale.ToString(CultureInfo.InvariantCulture) |
| 59 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}) |
| 60 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 60 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 61 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(ShotDetailMonitor(f)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 61 | local-declaration | 지역 변수를 선언합니다: var data=await BuildActualShotDetail(ShotDetailMonitor(f)); |
| 61 | local-declaration | 지역 변수를 선언합니다: var row=data.CalculationRows.Single(r=>r.Key=="REVIEW"); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: row=data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(row,.012*scale/100,-.023*scale/100) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.Description.Contains("X 0.012000 / Y -0.023000") && row.Description.Contains(scale+"%")) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Description.Contains("X 0.012000 / Y -0.023000") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Description.Contains(scale+"%") |
| 64 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(stored.Rows.Single().ReviewOffsetX==.012) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: stored.Rows.Single() |
| 64 | local-declaration | 지역 변수를 선언합니다: var stored=await f.Offsets.LoadLatest("QA"); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: stored=await f.Offsets.LoadLatest("QA") |
| 67 | await | 비동기 완료를 기다립니다: await Check("monitor_review_init_and_absence_are_empty_but_measured_zero_is_valid", () => MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); var none=await BuildActualShotDetail(monitor);True(none.Calcu |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_review_init_and_absence_are_empty_but_measured_zero_is_valid", () => MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); var none=await BuildActualShotDetail(monitor);True(none.C… |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); var none=await BuildActualShotDetail(monitor);True(none.CalculationRows.Single(r=>r.Key=="REVIEW").X=="—"); await f.Offsets.SaveNew("QA",[new… |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 69 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 69 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 70 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(monitor) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(monitor) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(none.CalculationRows.Single(r=>r.Key=="REVIEW").X=="—") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: none.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 70 | local-declaration | 지역 변수를 선언합니다: var none=await BuildActualShotDetail(monitor); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: none=await BuildActualShotDetail(monitor) |
| 71 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 71 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true} |
| 72 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(monitor) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(monitor) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(measured.CalculationRows.Single(r=>r.Key=="REVIEW"),0,0) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 72 | local-declaration | 지역 변수를 선언합니다: var measured=await BuildActualShotDetail(monitor); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: measured=await BuildActualShotDetail(monitor) |
| 73 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 73 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 73 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 74 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(monitor) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(monitor) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: init.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 74 | local-declaration | 지역 변수를 선언합니다: var init=await BuildActualShotDetail(monitor); |
| 74 | local-declaration | 지역 변수를 선언합니다: var row=init.CalculationRows.Single(r=>r.Key=="REVIEW"); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: init=await BuildActualShotDetail(monitor) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: row=init.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.X=="—" && row.Y=="—" && row.Description.Contains("Offset Init")) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Description.Contains("Offset Init") |
| 77 | await | 비동기 완료를 기다립니다: await Check("monitor_review_subtenth_micron_value_remains_visible_in_shot_detail", () => MonitorSta(async () => { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.000012,-.000023){IsDesignCoordinate=true}]); var data= |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_review_subtenth_micron_value_remains_visible_in_shot_detail", () => MonitorSta(async () => { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.000012,-.000023){IsDesignCoordinate=true}]); var d… |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.000012,-.000023){IsDesignCoordinate=true}]); var data=await BuildActualShotDetail(ShotDetailMonitor(f));var row=data.CalculationRows.… |
| 79 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 79 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.000012,-.000023){IsDesignCoordinate=true}]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.000012,-.000023){IsDesignCoordinate=true}]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.000012,-.000023){IsDesignCoordinate=true} |
| 79 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 80 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(ShotDetailMonitor(f)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 80 | local-declaration | 지역 변수를 선언합니다: var data=await BuildActualShotDetail(ShotDetailMonitor(f)); |
| 80 | local-declaration | 지역 변수를 선언합니다: var row=data.CalculationRows.Single(r=>r.Key=="REVIEW"); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: row=data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.X=="0.000012" && row.Y=="-0.000023") |
| 83 | await | 비동기 완료를 기다립니다: await Check("monitor_latest_file_overrides_stale_recipe_setting_values_without_mutating_them", () => MonitorSta(async () => { var f=new Fixture(recipeOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="9",["CELL1_A1_REVIEW_OFFSET_Y"]="8 |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_latest_file_overrides_stale_recipe_setting_values_without_mutating_them", () => MonitorSta(async () => { var f=new Fixture(recipeOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="9",["CELL1_A1_REVIEW_OFFSET_Y"… |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture(recipeOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="9",["CELL1_A1_REVIEW_OFFSET_Y"]="8"}, settingOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="7",["CELL1_A1_REVIEW_OFFSET_Y"]="6… |
| 85 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_REVIEW_OFFSET_X"]="9" |
| 85 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_REVIEW_OFFSET_Y"]="8" |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["CELL1_A1_REVIEW_OFFSET_X"]="9",["CELL1_A1_REVIEW_OFFSET_Y"]="8"} |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(recipeOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="9",["CELL1_A1_REVIEW_OFFSET_Y"]="8"}, settingOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="7",["CELL1_A1_REVIEW_OFFSET_Y"]="6"}) |
| 85 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(recipeOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="9",["CELL1_A1_REVIEW_OFFSET_Y"]="8"}, settingOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="7",["CELL1_A1_REVIEW_OFFSET_Y"]="6"}); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(recipeOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="9",["CELL1_A1_REVIEW_OFFSET_Y"]="8"}, settingOverrides:new(){["CELL1_A1_REVIEW_OFFSET_X"]="7",["CELL1_A1_REVIEW_OFFSET_Y"]="6"}) |
| 86 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_REVIEW_OFFSET_X"]="7" |
| 86 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_REVIEW_OFFSET_Y"]="6" |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["CELL1_A1_REVIEW_OFFSET_X"]="7",["CELL1_A1_REVIEW_OFFSET_Y"]="6"} |
| 87 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 87 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 88 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(ShotDetailMonitor(f)) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(data.CalculationRows.Single(r=>r.Key=="REVIEW"),.012,-.023) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 88 | local-declaration | 지역 변수를 선언합니다: var data=await BuildActualShotDetail(ShotDetailMonitor(f)); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Recipe.Parameters.Single(p=>p.Key=="CELL1_A1_REVIEW_OFFSET_X").Value=="9") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Recipe.Parameters.Single(p=>p.Key=="CELL1_A1_REVIEW_OFFSET_X") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.SettingRows.Single(p=>p.Key=="CELL1_A1_REVIEW_OFFSET_X").Value=="7") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SettingRows.Single(p=>p.Key=="CELL1_A1_REVIEW_OFFSET_X") |
| 92 | await | 비동기 완료를 기다립니다: await Check("monitor_restored_review_rows_roundtrip_through_writer_and_actual_detail", () => MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); foreach(var pair in new[]{(.012,-.023),(.031,.042),(.012,- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_restored_review_rows_roundtrip_through_writer_and_actual_detail", () => MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); foreach(var pair in new[]{(.012,-.023),(.031,.042),(.0… |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); foreach(var pair in new[]{(.012,-.023),(.031,.042),(.012,-.023),(.031,.042)}) { await f.Offsets.SaveNew("QA",[new(1,"A1",pair.Item1,pair.Item… |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 94 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 94 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 95 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in new[]{(.012,-.023),(.031,.042),(.012,-.023),(.031,.042)}) |
| 97 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 97 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",pair.Item1,pair.Item2){IsDesignCoordinate=true}]) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",pair.Item1,pair.Item2){IsDesignCoordinate=true}]) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",pair.Item1,pair.Item2){IsDesignCoordinate=true} |
| 98 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(monitor) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(monitor) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(data.CalculationRows.Single(r=>r.Key=="REVIEW"),pair.Item1,pair.Item2) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 98 | local-declaration | 지역 변수를 선언합니다: var data=await BuildActualShotDetail(monitor); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildActualShotDetail(monitor) |
| 101 | await | 비동기 완료를 기다립니다: await Check("monitor_legacy_scanner_saved_row_is_converted_once_not_as_design_twice", () => MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_legacy_scanner_saved_row_is_converted_once_not_as_design_twice", () => MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCA… |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}); await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023)]); var dat… |
| 103 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_XY_FLIP"]="OFF" |
| 103 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_X_FLIP"]="OFF" |
| 103 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_Y_FLIP"]="OFF" |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"} |
| 103 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}) |
| 104 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023)]) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023)]) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023) |
| 105 | await | 비동기 완료를 기다립니다: await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildActualShotDetail(ShotDetailMonitor(f)) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 105 | local-declaration | 지역 변수를 선언합니다: var data=await BuildActualShotDetail(ShotDetailMonitor(f)); |
| 105 | local-declaration | 지역 변수를 선언합니다: var row=data.CalculationRows.Single(r=>r.Key=="REVIEW"); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildActualShotDetail(ShotDetailMonitor(f)) |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: row=data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(row,.012,.023) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.Description.Contains("SCANNER")) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.Description.Contains("SCANNER") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMonitorShotDetailChecks"]
 N0["L15 foreach"]
 M -->|포함| N0
 N1["L21 foreach"]
 N0 -->|포함| N1
 N2["L31 if"]
 N1 -->|포함| N2
 N3["L57 foreach"]
 M -->|포함| N3
 N4["L95 foreach"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShotDetailMonitor` · L109–124

[tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:109–124](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs#L109-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CMenuMonitor Program.ShotDetailMonitor(Program.Fixture) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CMenuMonitor |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 111 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | f.Recipe.Parameters.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 119 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | CShotCoordinatePlanBuilder.BuildDesignShots(p).First | resolved | Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>.First<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT>() |
| 119 | CShotCoordinatePlanBuilder.BuildDesignShots | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Recipe.ST_DESIGN_SHOT_POINT> Drilling.Common.Recipe.CShotCoordinatePlanBuilder.BuildDesignShots(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:215 |
| 120 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 121 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | new Dictionary<string,object?> | resolved | System.Collections.Generic.Dictionary<string, object?>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f,new DisplayOffsets(),()=>Task.CompletedTask) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 111 | local-declaration | 지역 변수를 선언합니다: var monitor=DisplayMonitor(f,new DisplayOffsets(),()=>Task.CompletedTask); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: monitor=DisplayMonitor(f,new DisplayOffsets(),()=>Task.CompletedTask) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_reviewOffsetFile",f.Offsets) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_settingManager",f.Settings) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateBasis","DESIGN") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedCellNo",1) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateIsCellDetailVisible",true) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedShotKey","CELL1_SHOT1") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase) |
| 117 | local-declaration | 지역 변수를 선언합니다: var p=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: p=f.Recipe.Parameters.ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase) |
| 118 | assignment | 값을 대상에 대입합니다: p[s.Key]=s.Value |
| 118 | foreach | 컬렉션 요소를 순회합니다: foreach (var s in f.SettingRows) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedShotKey",CShotCoordinatePlanBuilder.BuildDesignShots(p).First().ShotKey) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(p).First() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.BuildDesignShots(p) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateSelectedOffsetKeys",new HashSet<string>(["RECIPE","HEAD_DEFAULT","FIRST_BEAM","REVIEW","ALIGN","SHIFT"],StringComparer.OrdinalIgnoreCase)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(["RECIPE","HEAD_DEFAULT","FIRST_BEAM","REVIEW","ALIGN","SHIFT"],StringComparer.OrdinalIgnoreCase) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateOffsetPreviewMinimum",-5.0) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateOffsetPreviewMaximum",5.0) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_lastNotifiedLiveValues",new Dictionary<string,object?>(StringComparer.Ordinal)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,object?>(StringComparer.Ordinal) |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return monitor; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShotDetailMonitor"]
 N0["L118 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildActualShotDetail` · L125–131

[tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:125–131](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs#L125-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VIEWER_DATA> Program.BuildActualShotDetail(Drilling.UI.Menu.Menus.CMenuMonitor) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VIEWER_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| monitor | Drilling.UI.Menu.Menus.CMenuMonitor | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 127 | typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 127 | typeof(CMenuMonitor).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 128 | typeof(CMenuMonitor).GetMethod("ApplyCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 128 | typeof(CMenuMonitor).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 129 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 127 | await | 비동기 완료를 기다립니다: await (Task<ST_MONITOR_COORDINATE_VIEWER_DATA>)typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None])! |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None]) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 127 | local-declaration | 지역 변수를 선언합니다: var data=await (Task<ST_MONITOR_COORDINATE_VIEWER_DATA>)typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None])!; |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: data=await (Task<ST_MONITOR_COORDINATE_VIEWER_DATA>)typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None])! |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("ApplyCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[data]) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("ApplyCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.CalculationRows.Count>0 && monitor.CoordinateCalculationRows.Count>0) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return data; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NearReview` · L132–133

[tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:132–133](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs#L132-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.NearReview(Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 133 | True | candidate | OverloadResolutionFailure |
| 133 | Math.Abs | resolved | double System.Math.Abs(double) |
| 133 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 133 | Math.Abs | resolved | double System.Math.Abs(double) |
| 133 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(double.Parse(row.X,CultureInfo.InvariantCulture)-x)<.00000051 && Math.Abs(double.Parse(row.Y,CultureInfo.InvariantCulture)-y)<.00000051) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(double.Parse(row.X,CultureInfo.InvariantCulture)-x) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(row.X,CultureInfo.InvariantCulture) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(double.Parse(row.Y,CultureInfo.InvariantCulture)-y) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(row.Y,CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MonitorSta` · L134–144

[tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:134–144](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs#L134-L144)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.MonitorSta(System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs:208:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| body | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 136 | new TaskCompletionSource | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 137 | new Thread | candidate | OverloadResolutionFailure |
| 139 | SynchronizationContext.SetSynchronizationContext | candidate | OverloadResolutionFailure |
| 139 | new DispatcherSynchronizationContext | unresolved | None |
| 140 | dispatcher.InvokeAsync | unresolved | None |
| 140 | body | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 140 | done.SetResult | resolved | void System.Threading.Tasks.TaskCompletionSource.SetResult() |
| 140 | done.SetException | resolved | void System.Threading.Tasks.TaskCompletionSource.SetException(System.Exception) |
| 140 | dispatcher.BeginInvokeShutdown | unresolved | None |
| 141 | Dispatcher.Run | unresolved | None |
| 143 | thread.SetApartmentState | resolved | void System.Threading.Thread.SetApartmentState(System.Threading.ApartmentState) |
| 143 | thread.Start | resolved | void System.Threading.Thread.Start() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 136 | local-declaration | 지역 변수를 선언합니다: var done=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously); |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: done=new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thread(()=> { var dispatcher=Dispatcher.CurrentDispatcher;SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext(dispatcher)); dispatcher.InvokeAsync(async()=>{try{await body();done.Set… |
| 137 | local-declaration | 지역 변수를 선언합니다: var thread=new Thread(()=> { var dispatcher=Dispatcher.CurrentDispatcher;SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext(dispatcher)); dispatcher.InvokeAsync(async()=>{try{await body();done.Se |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: thread=new Thread(()=> { var dispatcher=Dispatcher.CurrentDispatcher;SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext(dispatcher)); dispatcher.InvokeAsync(async()=>{try{await body();done.SetRes |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext(dispatcher)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherSynchronizationContext(dispatcher) |
| 139 | local-declaration | 지역 변수를 선언합니다: var dispatcher=Dispatcher.CurrentDispatcher; |
| 139 | variable-initializer | 변수의 초기값을 지정합니다: dispatcher=Dispatcher.CurrentDispatcher |
| 140 | await | 비동기 완료를 기다립니다: await body() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.InvokeAsync(async()=>{try{await body();done.SetResult();}catch(Exception e){done.SetException(e);}finally{dispatcher.BeginInvokeShutdown(DispatcherPriority.Background);}}) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: done.SetResult() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: done.SetException(e) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dispatcher.BeginInvokeShutdown(DispatcherPriority.Background) |
| 140 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 140 | finally | 종료 정리 구간입니다: finally |
| 140 | try | 예외 처리 범위입니다: try |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Run() |
| 143 | assignment | 값을 대상에 대입합니다: thread.IsBackground=true |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: thread.SetApartmentState(ApartmentState.STA) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: thread.Start() |
| 143 | return | 호출자에게 값 또는 제어를 반환합니다: return done.Task; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MonitorSta"]
 N0["L140 catch"]
 M -->|포함| N0
 N1["L140 finally"]
 M -->|포함| N1
 N2["L140 try"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/MonitorShotDetailCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
