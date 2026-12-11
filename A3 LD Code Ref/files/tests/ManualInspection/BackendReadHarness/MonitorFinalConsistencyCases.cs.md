# tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 95d2777df6ff3f5182387e3cee5bb3c7f619c03b3c69a4bad9cd72767c56746b |
| 파일 분류 | code |
| 원본 크기/행 | 12,716 bytes / 159 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/d35e16784cc31d4362b4.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 7–159 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunMonitorFinalConsistencyChecks | MethodDeclaration | L10–152 | System.Threading.Tasks.Task Program.RunMonitorFinalConsistencyChecks() |
| BuildMonitorConsistencyData | MethodDeclaration | L153–158 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VIEWER_DATA> Program.BuildMonitorConsistencyData(Drilling.UI.Menu.Menus.CMenuMonitor) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunMonitorFinalConsistencyChecks` · L10–152

[tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs:10–152](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs#L10-L152)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunMonitorFinalConsistencyChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs:137:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Check | candidate | OverloadResolutionFailure |
| 12 | MonitorSta | candidate | OverloadResolutionFailure |
| 14 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 15 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | True | candidate | OverloadResolutionFailure |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | data.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 19 | data.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 20 | True | candidate | OverloadResolutionFailure |
| 20 | data.ReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 22 | Check | candidate | OverloadResolutionFailure |
| 22 | MonitorSta | candidate | OverloadResolutionFailure |
| 24 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 25 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 28 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 29 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 30 | True | candidate | OverloadResolutionFailure |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 33 | Check | candidate | OverloadResolutionFailure |
| 33 | MonitorSta | candidate | OverloadResolutionFailure |
| 37 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 37 | scale.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 38 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 38 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | data.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | data.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 41 | (.012*scale/100).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | data.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | data.ReviewSavedInfoText.Contains | candidate | OverloadResolutionFailure |
| 43 | data.ReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | data.ReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 44 | data.ReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 44 | data.ReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | data.CalculationRows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Any<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 46 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | (await f.Offsets.LoadLatest("QA")).Rows.Single | unresolved | None |
| 47 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 48 | True | candidate | OverloadResolutionFailure |
| 51 | Check | candidate | OverloadResolutionFailure |
| 51 | MonitorSta | candidate | OverloadResolutionFailure |
| 53 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 54 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 54 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | True | candidate | OverloadResolutionFailure |
| 60 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 62 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Check | candidate | OverloadResolutionFailure |
| 65 | MonitorSta | candidate | OverloadResolutionFailure |
| 67 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 68 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 68 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | True | candidate | OverloadResolutionFailure |
| 70 | data.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | data.ReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 72 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 74 | Check | candidate | OverloadResolutionFailure |
| 74 | MonitorSta | candidate | OverloadResolutionFailure |
| 76 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | none.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 77 | none.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 78 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 78 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | measured.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 80 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 80 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | init.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 81 | init.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 83 | Check | candidate | OverloadResolutionFailure |
| 83 | MonitorSta | candidate | OverloadResolutionFailure |
| 85 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 85 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 88 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 89 | NearReview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | monitor.CoordinateCalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | Equals | resolved | bool object.Equals(object?, object?) |
| 90 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 91 | monitor.CoordinateReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 92 | True | candidate | OverloadResolutionFailure |
| 92 | monitor.CoordinateReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 92 | monitor.CoordinateReviewSavedInfoToolTip.Contains | candidate | OverloadResolutionFailure |
| 94 | Check | candidate | OverloadResolutionFailure |
| 96 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | DisplayVersion | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 99 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 100 | True | candidate | OverloadResolutionFailure |
| 100 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 100 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | monitor.CoordinateReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 102 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 102 | True | candidate | OverloadResolutionFailure |
| 102 | monitor.CoordinateReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 104 | Check | candidate | OverloadResolutionFailure |
| 106 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 106 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 108 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 111 | Check | candidate | OverloadResolutionFailure |
| 113 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | DisplayMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 121 | True | candidate | OverloadResolutionFailure |
| 121 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 121 | monitor.CoordinateReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 123 | Check | candidate | OverloadResolutionFailure |
| 123 | MonitorSta | candidate | OverloadResolutionFailure |
| 125 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | True | candidate | OverloadResolutionFailure |
| 129 | discarded.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | discarded.ReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 130 | GetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | monitor.RefreshLiveData | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CMenuMonitor.RefreshLiveData(System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:916 |
| 134 | True | candidate | OverloadResolutionFailure |
| 134 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 136 | Check | candidate | OverloadResolutionFailure |
| 136 | MonitorSta | candidate | OverloadResolutionFailure |
| 138 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | new DisplayOffsets | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 138 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | SetDisplay | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 141 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | True | candidate | OverloadResolutionFailure |
| 142 | discarded.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 143 | True | candidate | OverloadResolutionFailure |
| 143 | monitor.CoordinateReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 143 | monitor.CoordinateReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 145 | Check | candidate | OverloadResolutionFailure |
| 145 | MonitorSta | candidate | OverloadResolutionFailure |
| 147 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 147 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | BuildMonitorConsistencyData | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | ShotDetailMonitor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | True | candidate | OverloadResolutionFailure |
| 149 | data.ReviewSavedInfoToolTip.Contains | resolved | bool string.Contains(string) |
| 149 | data.ReviewSavedInfoText.Contains | resolved | bool string.Contains(string) |
| 150 | True | candidate | OverloadResolutionFailure |
| 150 | data.CalculationRows.Single | resolved | Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>.Single<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_CALCULATION_ROW, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | await | 비동기 완료를 기다립니다: await Check("monitor_explicit_unknown_recipe_never_falls_back_to_first_model_csv", () => MonitorSta(async () => { var f = new Fixture { Selected = "MISSING-MODEL" }; await f.Offsets.SaveNew("QA", [new(1,"A1",.012,-.023) { IsDesign |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_explicit_unknown_recipe_never_falls_back_to_first_model_csv", () => MonitorSta(async () => { var f = new Fixture { Selected = "MISSING-MODEL" }; await f.Offsets.SaveNew("QA", [new(1,"A1",.012,-.023) { IsDe… |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f = new Fixture { Selected = "MISSING-MODEL" }; await f.Offsets.SaveNew("QA", [new(1,"A1",.012,-.023) { IsDesignCoordinate=true }]); var monitor = ShotDetailMonitor(f); var data = await Build… |
| 14 | assignment | 값을 대상에 대입합니다: Selected = "MISSING-MODEL" |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture { Selected = "MISSING-MODEL" } |
| 14 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture { Selected = "MISSING-MODEL" }; |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture { Selected = "MISSING-MODEL" } |
| 15 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 15 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA", [new(1,"A1",.012,-.023) { IsDesignCoordinate=true }]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA", [new(1,"A1",.012,-.023) { IsDesignCoordinate=true }]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023) { IsDesignCoordinate=true } |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 16 | local-declaration | 지역 변수를 선언합니다: var monitor = ShotDetailMonitor(f); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: monitor = ShotDetailMonitor(f) |
| 17 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 17 | local-declaration | 지역 변수를 선언합니다: var data = await BuildMonitorConsistencyData(monitor); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: data = await BuildMonitorConsistencyData(monitor) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.CalculationRows.Count == 0 && data.ShotCoordinateRows.Count == 0) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoText.Contains("MISSING-MODEL") && data.ReviewSavedInfoText.Contains("다른 모델")) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains("MISSING-MODEL") |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains("다른 모델") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!data.ReviewSavedInfoToolTip.Contains("reviewoffset.csv")) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains("reviewoffset.csv") |
| 22 | await | 비동기 완료를 기다립니다: await Check("monitor_removed_selected_recipe_clears_previous_shot_once_instead_of_showing_wrong_model", () => MonitorSta(async () => { var f=new Fixture(); var monitor=ShotDetailMonitor(f); await f.Offsets.SaveNew("QA",[new(1,"A1" |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_removed_selected_recipe_clears_previous_shot_once_instead_of_showing_wrong_model", () => MonitorSta(async () => { var f=new Fixture(); var monitor=ShotDetailMonitor(f); await f.Offsets.SaveNew("QA",[new(1,… |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture(); var monitor=ShotDetailMonitor(f); await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]); await BuildMonitorConsistencyData(monitor); True(monitor.Co… |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 24 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 24 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 25 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 25 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 26 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateCalculationRows.Count>0) |
| 27 | local-declaration | 지역 변수를 선언합니다: var builds=0; |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: builds=0 |
| 28 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_refreshCurrentScreen",(Func<Task>)(async()=>{builds++;await BuildMonitorConsistencyData(monitor);})) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 29 | assignment | 값을 대상에 대입합니다: f.Selected="REMOVED" |
| 29 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 29 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(builds==1 && monitor.CoordinateCalculationRows.Count==0) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoText.Contains("REMOVED")) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("REMOVED") |
| 33 | await | 비동기 완료를 기다립니다: await Check("monitor_saved_design_microns_and_scanner_millimetres_are_separate_nonadditive_info", () => MonitorSta(async () => { foreach(var scale in new[]{0,50,100,200}) { var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_ |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_saved_design_microns_and_scanner_millimetres_are_separate_nonadditive_info", () => MonitorSta(async () => { foreach(var scale in new[]{0,50,100,200}) { var f=new Fixture(settingOverrides:new(){["REVIEW_OFF… |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { foreach(var scale in new[]{0,50,100,200}) { var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}); var saved=await f.Offsets.SaveNew("QA"… |
| 35 | foreach | 컬렉션 요소를 순회합니다: foreach (var scale in new[]{0,50,100,200}) |
| 37 | assignment | 값을 대상에 대입합니다: ["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)} |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: scale.ToString(CultureInfo.InvariantCulture) |
| 37 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]=scale.ToString(CultureInfo.InvariantCulture)}) |
| 38 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 38 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 38 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 39 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 39 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 39 | local-declaration | 지역 변수를 선언합니다: var data=await BuildMonitorConsistencyData(monitor); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildMonitorConsistencyData(monitor) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoText.Contains("저장 DESIGN µm: X 12.000 / Y -23.000")) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains("저장 DESIGN µm: X 12.000 / Y -23.000") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoText.Contains("적용 SCANNER mm: X "+(.012*scale/100).ToString("F6",CultureInfo.InvariantCulture))) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains("적용 SCANNER mm: X "+(.012*scale/100).ToString("F6",CultureInfo.InvariantCulture)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (.012*scale/100).ToString("F6",CultureInfo.InvariantCulture) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoText.Contains("Scale "+scale+"%")) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains("Scale "+scale+"%") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoText.Contains(saved.FileName) && data.ReviewSavedInfoToolTip.Contains(saved.ContentSha256)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains(saved.FileName) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains(saved.ContentSha256) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoToolTip.Contains(saved.FilePath) && data.ReviewSavedInfoToolTip.Contains("모델 QA") && data.ReviewSavedInfoToolTip.Contains("Shot A1")) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains(saved.FilePath) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains("모델 QA") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains("Shot A1") |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!data.CalculationRows.Any(row=>row.Key is "REVIEW_SAVED" or "CSV_REVIEW")) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Any(row=>row.Key is "REVIEW_SAVED" or "CSV_REVIEW") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(data.CalculationRows.Single(row=>row.Key=="REVIEW"),.012*scale/100,-.023*scale/100) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(row=>row.Key=="REVIEW") |
| 47 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).Rows.Single().ReviewOffsetX==.012) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await f.Offsets.LoadLatest("QA")).Rows.Single() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoText==data.ReviewSavedInfoText) |
| 51 | await | 비동기 완료를 기다립니다: await Check("monitor_saved_info_same_csv_is_basis_independent_while_applied_row_uses_selected_axes", () => MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="ON",["H01_SCANNER_X_FLIP"]="ON", |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_saved_info_same_csv_is_basis_independent_while_applied_row_uses_selected_axes", () => MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="ON",["H01_SCANNER_X_FLIP"]="… |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="ON",["H01_SCANNER_X_FLIP"]="ON",["H01_SCANNER_Y_FLIP"]="OFF"}); await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoor… |
| 53 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_XY_FLIP"]="ON" |
| 53 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_X_FLIP"]="ON" |
| 53 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_Y_FLIP"]="OFF" |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="ON",["H01_SCANNER_X_FLIP"]="ON",["H01_SCANNER_Y_FLIP"]="OFF"}) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_SCANNER_XY_FLIP"]="ON",["H01_SCANNER_X_FLIP"]="ON",["H01_SCANNER_Y_FLIP"]="OFF"} |
| 53 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="ON",["H01_SCANNER_X_FLIP"]="ON",["H01_SCANNER_Y_FLIP"]="OFF"}); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="ON",["H01_SCANNER_X_FLIP"]="ON",["H01_SCANNER_Y_FLIP"]="OFF"}) |
| 54 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 54 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 55 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 55 | local-declaration | 지역 변수를 선언합니다: string? original=null; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: original=null |
| 56 | foreach | 컬렉션 요소를 순회합니다: foreach (var basis in new[]{"DESIGN","SCANNER","REVIEW_CAMERA"}) |
| 58 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateBasis",basis) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 58 | local-declaration | 지역 변수를 선언합니다: var data=await BuildMonitorConsistencyData(monitor); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildMonitorConsistencyData(monitor) |
| 59 | assignment | 값을 대상에 대입합니다: original??=data.ReviewSavedInfoText |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoText==original) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 60 | local-declaration | 지역 변수를 선언합니다: var row=data.CalculationRows.Single(r=>r.Key=="REVIEW"); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: row=data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 61 | conditional-expression | 조건에 따라 결과식을 선택합니다: basis=="SCANNER"?(-.023,.012):basis=="REVIEW_CAMERA"?(.012,.023):(.012,-.023) |
| 61 | conditional-expression | 조건에 따라 결과식을 선택합니다: basis=="REVIEW_CAMERA"?(.012,.023):(.012,-.023) |
| 61 | local-declaration | 지역 변수를 선언합니다: var expected=basis=="SCANNER"?(-.023,.012):basis=="REVIEW_CAMERA"?(.012,.023):(.012,-.023); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: expected=basis=="SCANNER"?(-.023,.012):basis=="REVIEW_CAMERA"?(.012,.023):(.012,-.023) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(row,expected.Item1,expected.Item2) |
| 65 | await | 비동기 완료를 기다립니다: await Check("monitor_legacy_scanner_info_converts_stored_value_once_to_design_microns", () => MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANN |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_legacy_scanner_info_converts_stored_value_once_to_design_microns", () => MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_S… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}); await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023)]); var dat… |
| 67 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_XY_FLIP"]="OFF" |
| 67 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_X_FLIP"]="OFF" |
| 67 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_Y_FLIP"]="OFF" |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"} |
| 67 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["H01_SCANNER_XY_FLIP"]="OFF",["H01_SCANNER_X_FLIP"]="OFF",["H01_SCANNER_Y_FLIP"]="OFF"}) |
| 68 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023)]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023)]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023) |
| 69 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(ShotDetailMonitor(f)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(ShotDetailMonitor(f)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 69 | local-declaration | 지역 변수를 선언합니다: var data=await BuildMonitorConsistencyData(ShotDetailMonitor(f)); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildMonitorConsistencyData(ShotDetailMonitor(f)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoText.Contains("저장 DESIGN µm: X 12.000 / Y 23.000")) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains("저장 DESIGN µm: X 12.000 / Y 23.000") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoToolTip.Contains("원본 좌표계 SCANNER / mm")) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains("원본 좌표계 SCANNER / mm") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(data.CalculationRows.Single(r=>r.Key=="REVIEW"),.012,.023) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |
| 74 | await | 비동기 완료를 기다립니다: await Check("monitor_info_distinguishes_no_file_init_and_real_measured_zero", () => MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); var none=await BuildMonitorConsistencyData(monitor);True(none.Revie |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_info_distinguishes_no_file_init_and_real_measured_zero", () => MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); var none=await BuildMonitorConsistencyData(monitor);True(none.R… |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();var monitor=ShotDetailMonitor(f); var none=await BuildMonitorConsistencyData(monitor);True(none.ReviewSavedInfoText.Contains("CSV 없음") && none.ReviewSavedInfoText.Contains("보정… |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 76 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 76 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 77 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(none.ReviewSavedInfoText.Contains("CSV 없음") && none.ReviewSavedInfoText.Contains("보정값 없음")) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: none.ReviewSavedInfoText.Contains("CSV 없음") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: none.ReviewSavedInfoText.Contains("보정값 없음") |
| 77 | local-declaration | 지역 변수를 선언합니다: var none=await BuildMonitorConsistencyData(monitor); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: none=await BuildMonitorConsistencyData(monitor) |
| 78 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 78 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true} |
| 79 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(measured.ReviewSavedInfoText.Contains("저장 DESIGN µm: X 0.000 / Y 0.000")) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.ReviewSavedInfoText.Contains("저장 DESIGN µm: X 0.000 / Y 0.000") |
| 79 | local-declaration | 지역 변수를 선언합니다: var measured=await BuildMonitorConsistencyData(monitor); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: measured=await BuildMonitorConsistencyData(monitor) |
| 80 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 80 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 80 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 81 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(init.ReviewSavedInfoText.Contains("보정값 없음") && !init.ReviewSavedInfoText.Contains("저장 DESIGN µm")) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: init.ReviewSavedInfoText.Contains("보정값 없음") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: init.ReviewSavedInfoText.Contains("저장 DESIGN µm") |
| 81 | local-declaration | 지역 변수를 선언합니다: var init=await BuildMonitorConsistencyData(monitor); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: init=await BuildMonitorConsistencyData(monitor) |
| 83 | await | 비동기 완료를 기다립니다: await Check("monitor_new_csv_updates_same_selected_shot_value_path_and_sha_together", () => MonitorSta(async () => { var f=new Fixture();var first=await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]); va |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_new_csv_updates_same_selected_shot_value_path_and_sha_together", () => MonitorSta(async () => { var f=new Fixture();var first=await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}])… |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();var first=await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]); var monitor=ShotDetailMonitor(f);await BuildMonitorConsistencyData(monitor);var key=… |
| 85 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 85 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 85 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 85 | local-declaration | 지역 변수를 선언합니다: var first=await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: first=await f.Offsets.SaveNew("QA",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 86 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 86 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 86 | local-declaration | 지역 변수를 선언합니다: var key=GetDisplay(monitor,"_coordinateSelectedShotKey"); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: key=GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 87 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_refreshCurrentScreen",(Func<Task>)(async()=>{await BuildMonitorConsistencyData(monitor);})) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 88 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 88 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.031,.042){IsDesignCoordinate=true}]) |
| 88 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.031,.042){IsDesignCoordinate=true}]) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.031,.042){IsDesignCoordinate=true} |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 88 | local-declaration | 지역 변수를 선언합니다: var next=await f.Offsets.SaveNew("QA",[new(1,"A1",.031,.042){IsDesignCoordinate=true}]); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: next=await f.Offsets.SaveNew("QA",[new(1,"A1",.031,.042){IsDesignCoordinate=true}]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NearReview(monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW"),.031,.042) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateCalculationRows.Single(r=>r.Key=="REVIEW") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Equals(key,GetDisplay(monitor,"_coordinateSelectedShotKey"))) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(key,GetDisplay(monitor,"_coordinateSelectedShotKey")) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateSelectedShotKey") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoText.Contains("X 31.000 / Y 42.000") && monitor.CoordinateReviewSavedInfoToolTip.Contains(next.ContentSha256)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("X 31.000 / Y 42.000") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains(next.ContentSha256) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoToolTip.Contains(next.FilePath) && !monitor.CoordinateReviewSavedInfoToolTip.Contains(first.FilePath)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains(next.FilePath) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains(first.FilePath) |
| 94 | await | 비동기 완료를 기다립니다: await Check("monitor_read_error_marks_previous_csv_stale_and_unchanged_success_clears_notice", async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=DisplayMonitor(f,store,()=>Task.CompletedTask); SetDisplay |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_read_error_marks_previous_csv_stale_and_unchanged_success_clears_notice", async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=DisplayMonitor(f,store,()=>Task.CompletedTask); SetDis… |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f,store,()=>Task.CompletedTask) |
| 96 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 96 | local-declaration | 지역 변수를 선언합니다: var store=new DisplayOffsets(); |
| 96 | local-declaration | 지역 변수를 선언합니다: var monitor=DisplayMonitor(f,store,()=>Task.CompletedTask); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: store=new DisplayOffsets() |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: monitor=DisplayMonitor(f,store,()=>Task.CompletedTask) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateReviewSavedInfo","CSV LAST-GOOD") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateReviewSavedToolTip","SHA last-good") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_coordinateReviewOffsetVersion",DisplayVersion("QA",store.Saved)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayVersion("QA",store.Saved) |
| 99 | assignment | 값을 대상에 대입합니다: store.OnRead=()=>throw new IOException("synthetic locked CSV") |
| 99 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("synthetic locked CSV") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 99 | throw | 예외를 발생/전달합니다: throw new IOException("synthetic locked CSV") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패") && monitor.CoordinateReviewSavedInfoText.Contains("LAST-GOOD")) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("LAST-GOOD") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoToolTip.Contains("synthetic locked CSV")) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains("synthetic locked CSV") |
| 102 | assignment | 값을 대상에 대입합니다: store.OnRead=null |
| 102 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoText=="CSV LAST-GOOD" && !monitor.CoordinateReviewSavedInfoToolTip.Contains("갱신 오류")) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains("갱신 오류") |
| 104 | await | 비동기 완료를 기다립니다: await Check("monitor_delayed_old_model_read_error_does_not_label_new_model_stale", async () => { var f=new Fixture();var store=new DisplayOffsets();var messages=new List<string>();var monitor=DisplayMonitor(f,store,()=>Task.Comple |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_delayed_old_model_read_error_does_not_label_new_model_stale", async () => { var f=new Fixture();var store=new DisplayOffsets();var messages=new List<string>();var monitor=DisplayMonitor(f,store,()=>Task.Co… |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f,store,()=>Task.CompletedTask) |
| 106 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 106 | local-declaration | 지역 변수를 선언합니다: var store=new DisplayOffsets(); |
| 106 | local-declaration | 지역 변수를 선언합니다: var messages=new List<string>(); |
| 106 | local-declaration | 지역 변수를 선언합니다: var monitor=DisplayMonitor(f,store,()=>Task.CompletedTask); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: store=new DisplayOffsets() |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: messages=new List<string>() |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: monitor=DisplayMonitor(f,store,()=>Task.CompletedTask) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_setStatusMessage",(Action<string>)messages.Add) |
| 108 | assignment | 값을 대상에 대입합니다: store.OnRead=()=>{f.Selected="NEXT";throw new IOException("old model read failed");} |
| 108 | assignment | 값을 대상에 대입합니다: f.Selected="NEXT" |
| 108 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("old model read failed") |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 108 | throw | 예외를 발생/전달합니다: throw new IOException("old model read failed"); |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(messages.Count==0 && !monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패")) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패") |
| 111 | await | 비동기 완료를 기다립니다: await Check("monitor_delayed_old_model_refresh_success_cannot_clear_new_model_error", async () => { var f=new Fixture();var store=new DisplayOffsets();CMenuMonitor? monitor=null; monitor=DisplayMonitor(f,store,()=> { f.Selected="N |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_delayed_old_model_refresh_success_cannot_clear_new_model_error", async () => { var f=new Fixture();var store=new DisplayOffsets();CMenuMonitor? monitor=null; monitor=DisplayMonitor(f,store,()=> { f.Selecte… |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 113 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 113 | local-declaration | 지역 변수를 선언합니다: var store=new DisplayOffsets(); |
| 113 | local-declaration | 지역 변수를 선언합니다: CMenuMonitor? monitor=null; |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: store=new DisplayOffsets() |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: monitor=null |
| 114 | assignment | 값을 대상에 대입합니다: monitor=DisplayMonitor(f,store,()=> { f.Selected="NEXT"; SetDisplay(monitor!,"_coordinateReviewOffsetError","new model read error"); return Task.CompletedTask; }) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayMonitor(f,store,()=> { f.Selected="NEXT"; SetDisplay(monitor!,"_coordinateReviewOffsetError","new model read error"); return Task.CompletedTask; }) |
| 116 | assignment | 값을 대상에 대입합니다: f.Selected="NEXT" |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor!,"_coordinateReviewOffsetError","new model read error") |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 120 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패") && monitor.CoordinateReviewSavedInfoToolTip.Contains("new model read error")) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패") |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains("new model read error") |
| 123 | await | 비동기 완료를 기다립니다: await Check("monitor_build_discards_old_model_csv_after_selection_changes_during_read_then_retries", () => MonitorSta(async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=ShotDetailMonitor(f); SetDisplay(mo |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_build_discards_old_model_csv_after_selection_changes_during_read_then_retries", () => MonitorSta(async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=ShotDetailMonitor(f); SetDispla… |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=ShotDetailMonitor(f); SetDisplay(monitor,"_reviewOffsetFile",store); store.OnRead=()=>{f.Selected="NEXT";return Task.CompletedTask;}… |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 125 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 125 | local-declaration | 지역 변수를 선언합니다: var store=new DisplayOffsets(); |
| 125 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: store=new DisplayOffsets() |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_reviewOffsetFile",store) |
| 127 | assignment | 값을 대상에 대입합니다: store.OnRead=()=>{f.Selected="NEXT";return Task.CompletedTask;} |
| 127 | assignment | 값을 대상에 대입합니다: f.Selected="NEXT" |
| 127 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 128 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 128 | local-declaration | 지역 변수를 선언합니다: var discarded=await BuildMonitorConsistencyData(monitor); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: discarded=await BuildMonitorConsistencyData(monitor) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(discarded.CalculationRows.Count==0 && discarded.ShotCoordinateRows.Count==0 && discarded.ReviewSavedInfoText.Contains("모델 전환 중")) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: discarded.ReviewSavedInfoText.Contains("모델 전환 중") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!discarded.ReviewSavedInfoToolTip.Contains("synthetic/offset.csv") && (string)GetDisplay(monitor,"_coordinateReviewOffsetVersion")=="") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: discarded.ReviewSavedInfoToolTip.Contains("synthetic/offset.csv") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetDisplay(monitor,"_coordinateReviewOffsetVersion") |
| 131 | assignment | 값을 대상에 대입합니다: f.Selected="QA" |
| 131 | assignment | 값을 대상에 대입합니다: store.OnRead=null |
| 132 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_refreshCurrentScreen",(Func<Task>)(async()=>{await BuildMonitorConsistencyData(monitor);})) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 133 | await | 비동기 완료를 기다립니다: await monitor.RefreshLiveData() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.RefreshLiveData() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(monitor.CoordinateCalculationRows.Count>0 && monitor.CoordinateReviewSavedInfoText.Contains("offset.csv")) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("offset.csv") |
| 136 | await | 비동기 완료를 기다립니다: await Check("monitor_build_discards_delayed_old_model_read_error_without_labeling_new_model_failed", () => MonitorSta(async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=ShotDetailMonitor(f); SetDisplay(mo |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_build_discards_delayed_old_model_read_error_without_labeling_new_model_failed", () => MonitorSta(async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=ShotDetailMonitor(f); SetDispla… |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();var store=new DisplayOffsets();var monitor=ShotDetailMonitor(f); SetDisplay(monitor,"_reviewOffsetFile",store); store.OnRead=()=>{f.Selected="NEXT";throw new IOException("dela… |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DisplayOffsets() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 138 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 138 | local-declaration | 지역 변수를 선언합니다: var store=new DisplayOffsets(); |
| 138 | local-declaration | 지역 변수를 선언합니다: var monitor=ShotDetailMonitor(f); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: store=new DisplayOffsets() |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: monitor=ShotDetailMonitor(f) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetDisplay(monitor,"_reviewOffsetFile",store) |
| 140 | assignment | 값을 대상에 대입합니다: store.OnRead=()=>{f.Selected="NEXT";throw new IOException("delayed old model IO failure");} |
| 140 | assignment | 값을 대상에 대입합니다: f.Selected="NEXT" |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("delayed old model IO failure") |
| 140 | throw | 예외를 발생/전달합니다: throw new IOException("delayed old model IO failure"); |
| 141 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(monitor) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(monitor) |
| 141 | local-declaration | 지역 변수를 선언합니다: var discarded=await BuildMonitorConsistencyData(monitor); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: discarded=await BuildMonitorConsistencyData(monitor) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(discarded.CalculationRows.Count==0 && discarded.ReviewSavedInfoText.Contains("모델 전환 중")) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: discarded.ReviewSavedInfoText.Contains("모델 전환 중") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!monitor.CoordinateReviewSavedInfoToolTip.Contains("delayed old model IO failure") && !monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패")) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoToolTip.Contains("delayed old model IO failure") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: monitor.CoordinateReviewSavedInfoText.Contains("갱신 실패") |
| 145 | await | 비동기 완료를 기다립니다: await Check("monitor_current_shot_row_is_not_borrowed_from_another_shot", () => MonitorSta(async () => { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"B1",.012,-.023){IsDesignCoordinate=true}]); var data=await BuildMoni |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("monitor_current_shot_row_is_not_borrowed_from_another_shot", () => MonitorSta(async () => { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"B1",.012,-.023){IsDesignCoordinate=true}]); var data=await Build… |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MonitorSta(async () => { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"B1",.012,-.023){IsDesignCoordinate=true}]); var data=await BuildMonitorConsistencyData(ShotDetailMonitor(f)); True(data.ReviewSavedInfoToo… |
| 147 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 147 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"B1",.012,-.023){IsDesignCoordinate=true}]) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"B1",.012,-.023){IsDesignCoordinate=true}]) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"B1",.012,-.023){IsDesignCoordinate=true} |
| 147 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 148 | await | 비동기 완료를 기다립니다: await BuildMonitorConsistencyData(ShotDetailMonitor(f)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMonitorConsistencyData(ShotDetailMonitor(f)) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShotDetailMonitor(f) |
| 148 | local-declaration | 지역 변수를 선언합니다: var data=await BuildMonitorConsistencyData(ShotDetailMonitor(f)); |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: data=await BuildMonitorConsistencyData(ShotDetailMonitor(f)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.ReviewSavedInfoToolTip.Contains("Shot A1") && data.ReviewSavedInfoText.Contains("보정값 없음")) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoToolTip.Contains("Shot A1") |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.ReviewSavedInfoText.Contains("보정값 없음") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(data.CalculationRows.Single(r=>r.Key=="REVIEW").X=="—") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: data.CalculationRows.Single(r=>r.Key=="REVIEW") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMonitorFinalConsistencyChecks"]
 N0["L35 foreach"]
 M -->|포함| N0
 N1["L56 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildMonitorConsistencyData` · L153–158

[tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs:153–158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs#L153-L158)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VIEWER_DATA> Program.BuildMonitorConsistencyData(Drilling.UI.Menu.Menus.CMenuMonitor) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.ST_MONITOR_COORDINATE_VIEWER_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs:137:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| monitor | Drilling.UI.Menu.Menus.CMenuMonitor | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 155 | typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 155 | typeof(CMenuMonitor).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 156 | typeof(CMenuMonitor).GetMethod("ApplyCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 156 | typeof(CMenuMonitor).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 155 | await | 비동기 완료를 기다립니다: await (Task<ST_MONITOR_COORDINATE_VIEWER_DATA>)typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None])! |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None]) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 155 | local-declaration | 지역 변수를 선언합니다: var data=await (Task<ST_MONITOR_COORDINATE_VIEWER_DATA>)typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None])!; |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: data=await (Task<ST_MONITOR_COORDINATE_VIEWER_DATA>)typeof(CMenuMonitor).GetMethod("BuildCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[CancellationToken.None])! |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("ApplyCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(monitor,[data]) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CMenuMonitor).GetMethod("ApplyCoordinateViewerData",BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 157 | return | 호출자에게 값 또는 제어를 반환합니다: return data; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/MonitorFinalConsistencyCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
