# tests/ManualInspection/ControllerHarness/CoverageCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 3a1e9b2423dc66e53ec69d0356e020329260b617cfbae767f0c9107411a4ed16 |
| 파일 분류 | code |
| 원본 크기/행 | 5,509 bytes / 84 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CoverageCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/bfb1c8316224e14caec6.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–84 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunCoverageChecks | MethodDeclaration | L10–70 | System.Threading.Tasks.Task Program.RunCoverageChecks() |
| CorrectionFixture | MethodDeclaration | L72–83 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) Program.CorrectionFixture() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunCoverageChecks` · L10–70

[tests/ManualInspection/ControllerHarness/CoverageCases.cs:10–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CoverageCases.cs#L10-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunCoverageChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CoverageCases.cs:191:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | Check | candidate | OverloadResolutionFailure |
| 14 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 16 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 17 | True | candidate | OverloadResolutionFailure |
| 17 | c.Snapshot.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.All<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 19 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | True | candidate | OverloadResolutionFailure |
| 23 | Check | candidate | OverloadResolutionFailure |
| 25 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Throws | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | c.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 34 | True | candidate | OverloadResolutionFailure |
| 35 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 42 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | new TextFieldParser | resolved | Microsoft.VisualBasic.FileIO.TextFieldParser.TextFieldParser(string) |
| 44 | parser.SetDelimiters | resolved | void Microsoft.VisualBasic.FileIO.TextFieldParser.SetDelimiters(params string[]) |
| 44 | parser.ReadFields | resolved | string[] Microsoft.VisualBasic.FileIO.TextFieldParser.ReadFields() |
| 44 | parser.ReadFields | resolved | string[] Microsoft.VisualBasic.FileIO.TextFieldParser.ReadFields() |
| 45 | header.Select((name, index) => (name, value: values[index])).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<(string name, string value)>.ToDictionary<(string name, string value), string, string>(System.Func<(string name, string value), string>, System.Func<(string name, string value), string>) |
| 45 | header.Select | resolved | System.Collections.Generic.IEnumerable<(string name, string value)> System.Collections.Generic.IEnumerable<string>.Select<string, (string name, string value)>(System.Func<string, int, (string name, string value)>) |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | row.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, string>.ContainsKey(string) |
| 46 | row.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, string>.ContainsKey(string) |
| 47 | row.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, string>.ContainsKey(string) |
| 47 | row.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, string>.ContainsKey(string) |
| 47 | row.ContainsKey | resolved | bool System.Collections.Generic.Dictionary<string, string>.ContainsKey(string) |
| 48 | True | candidate | OverloadResolutionFailure |
| 50 | True | candidate | OverloadResolutionFailure |
| 51 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | row["MEASUREMENT_BASIS"].Contains | resolved | bool string.Contains(string) |
| 54 | Check | candidate | OverloadResolutionFailure |
| 56 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | True | candidate | OverloadResolutionFailure |
| 59 | detail.Contains | resolved | bool string.Contains(string) |
| 59 | detail.Contains | resolved | bool string.Contains(string) |
| 60 | True | candidate | OverloadResolutionFailure |
| 62 | Check | candidate | OverloadResolutionFailure |
| 64 | CorrectionFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | f.Source.Points.Select((p, i) => i == 0 ? p with { Masked = true } : p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 65 | f.Source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 66 | Do | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | await | 비동기 완료를 기다립니다: await Check("existing_corrections_without_residual_are_not_displayed_as_current_measurements", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); True(c.Snapshot.Points.A |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("existing_corrections_without_residual_are_not_displayed_as_current_measurements", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); True(c.Snapshot.Poin… |
| 14 | assignment | 값을 대상에 대입합니다: var (f, c) = CorrectionFixture() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 15 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p => !p.HasMeasurementHistory && !p.UsesAppliedMeasurement&&p.MeasurementXUm is null)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p => !p.HasMeasurementHistory && !p.UsesAppliedMeasurement&&p.MeasurementXUm is null) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points.All(p => p.WorkingJudge == "UNMEASURED" && p.WorkingXUm is null && p.OriginalXUm is null && p.MeasurementToken == "" && p.CanBeReference&&!p.CanCopyAsReference)) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.All(p => p.WorkingJudge == "UNMEASURED" && p.WorkingXUm is null && p.OriginalXUm is null && p.MeasurementToken == "" && p.CanBeReference&&!p.CanCopyAsReference) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Snapshot.Points[0].BaseXUm,7) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[1].MeasurementXUm is null && c.Snapshot.Points[1].AppliedLevel == 0 && f.Saves == 0 && f.Executed.Count == 0) |
| 23 | await | 비동기 완료를 기다립니다: await Check("displayed_history_cannot_reapply_its_stored_offset_as_new_raw", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); await Throws(() => Do(c, EN_MANUAL_INSPECT |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("displayed_history_cannot_reapply_its_stored_offset_as_new_raw", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); await Throws(() => Do(c, EN_MANUAL_INS… |
| 25 | assignment | 값을 대상에 대입합니다: var (f, c) = CorrectionFixture() |
| 25 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 26 | await | 비동기 완료를 기다립니다: await Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Calculate, ["P1"])) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Calculate, ["P1"])) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Calculate, ["P1"]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Saves == 0 && c.Snapshot.Points[0].BaseXUm == 7 && !c.Snapshot.CanApply) |
| 29 | await | 비동기 완료를 기다립니다: await Check("fresh_direct_measurement_overrides_display_fallback_only", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.Move |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_direct_measurement_overrides_display_fallback_only", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.… |
| 31 | assignment | 값을 대상에 대입합니다: var (f, c) = CorrectionFixture() |
| 31 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 32 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1"]) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, ["P1"]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Snapshot.Points.Single(p => p.Key == "P1") |
| 33 | local-declaration | 지역 변수를 선언합니다: var p = c.Snapshot.Points.Single(p => p.Key == "P1"); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: p = c.Snapshot.Points.Single(p => p.Key == "P1") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.HasWorkingMeasurement && !p.UsesAppliedMeasurement && p.CanBeReference && p.Source == "MEASURED") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(p.MeasurementXUm!.Value, f.NewX) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(p.BaseXUm, 7) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.OriginalXUm == f.NewX && p.MeasurementToken.Length > 0 && f.Saves == 0) |
| 38 | await | 비동기 완료를 기다립니다: await Check("coverage_export_keeps_original_raw_columns_and_adds_display_basis", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var path = Path.Combine(f.StateDirecto |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("coverage_export_keeps_original_raw_columns_and_adds_display_basis", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); var path = Path.Combine(f.StateDir… |
| 40 | assignment | 값을 대상에 대입합니다: var (f, c) = CorrectionFixture() |
| 40 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 41 | assignment | 값을 대상에 대입합니다: c.ChooseFile = (_, _) => path |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.StateDirectory, "coverage-export.csv") |
| 41 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(f.StateDirectory, "coverage-export.csv"); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(f.StateDirectory, "coverage-export.csv") |
| 42 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ExportCsv) |
| 43 | assignment | 값을 대상에 대입합니다: TextFieldType = FieldType.Delimited |
| 43 | assignment | 값을 대상에 대입합니다: HasFieldsEnclosedInQuotes = true |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextFieldParser(path) { TextFieldType = FieldType.Delimited, HasFieldsEnclosedInQuotes = true } |
| 43 | using-declaration | 정리할 자원을 선언합니다: using var parser = new TextFieldParser(path) { TextFieldType = FieldType.Delimited, HasFieldsEnclosedInQuotes = true }; |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: parser = new TextFieldParser(path) { TextFieldType = FieldType.Delimited, HasFieldsEnclosedInQuotes = true } |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parser.SetDelimiters(",") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parser.ReadFields() |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parser.ReadFields() |
| 44 | local-declaration | 지역 변수를 선언합니다: var header = parser.ReadFields()!; |
| 44 | local-declaration | 지역 변수를 선언합니다: var values = parser.ReadFields()!; |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: header = parser.ReadFields()! |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: values = parser.ReadFields()! |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Select((name, index) => (name, value: values[index])).ToDictionary(p => p.name, p => p.value) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: header.Select((name, index) => (name, value: values[index])) |
| 45 | local-declaration | 지역 변수를 선언합니다: var row = header.Select((name, index) => (name, value: values[index])).ToDictionary(p => p.name, p => p.value); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: row = header.Select((name, index) => (name, value: values[index])).ToDictionary(p => p.name, p => p.value) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ContainsKey("MEASUREMENT_HISTORY") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ContainsKey("MEASUREMENT_BASIS") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.ContainsKey("MEASUREMENT_HISTORY") && row.ContainsKey("MEASUREMENT_BASIS") && row.ContainsKey("DISPLAY_DX_DESIGN_UM") && row.ContainsKey("DISPLAY_DY_DESIGN_UM") && row.ContainsKey("MEASUREMENT_LEVEL")) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ContainsKey("DISPLAY_DX_DESIGN_UM") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ContainsKey("DISPLAY_DY_DESIGN_UM") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ContainsKey("MEASUREMENT_LEVEL") |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row["WORK_JUDGE"] == "UNMEASURED" && row["WORK_DX_DESIGN_UM"] == "" && row["ORIGINAL_DX_DESIGN_UM"] == "" && row["ORIGINAL_RAW"] == "") |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row["DISPLAY_DX_DESIGN_UM"]=="") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(double.Parse(row["BASE_X_DESIGN_UM"], CultureInfo.InvariantCulture), 7) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(row["BASE_X_DESIGN_UM"], CultureInfo.InvariantCulture) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row["MEASUREMENT_BASIS"].Contains("유효 편차 없음") && row["MEASUREMENT_LEVEL"]=="" && f.Saves == 0) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row["MEASUREMENT_BASIS"].Contains("유효 편차 없음") |
| 54 | await | 비동기 완료를 기다립니다: await Check("point_history_explains_correction_coverage_and_keeps_null_original", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); string detail = ""; c.ShowDetails = ( |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("point_history_explains_correction_coverage_and_keeps_null_original", async () => { var (f, c) = CorrectionFixture(); await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe); string detail = ""; c.ShowDetails… |
| 56 | assignment | 값을 대상에 대입합니다: var (f, c) = CorrectionFixture() |
| 56 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 57 | assignment | 값을 대상에 대입합니다: c.ShowDetails = (_, text) => detail = text |
| 57 | assignment | 값을 대상에 대입합니다: detail = text |
| 57 | local-declaration | 지역 변수를 선언합니다: string detail = ""; |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: detail = "" |
| 58 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint, ["P1"]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint, ["P1"]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(detail.Contains("Level 없음") && detail.Contains("유효 편차 없음")) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: detail.Contains("Level 없음") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: detail.Contains("유효 편차 없음") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Snapshot.Points[0].OriginalXUm is null && c.Snapshot.Points[0].WorkingXUm is null && f.Saves == 0 && f.Executed.Count == 0) |
| 62 | await | 비동기 완료를 기다립니다: await Check("masked_stored_offset_is_excluded_from_measured_coverage", async () => { var (f, c) = CorrectionFixture(); f.Source = f.Source with { Points = f.Source.Points.Select((p, i) => i == 0 ? p with { Masked = true } : p).ToA |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("masked_stored_offset_is_excluded_from_measured_coverage", async () => { var (f, c) = CorrectionFixture(); f.Source = f.Source with { Points = f.Source.Points.Select((p, i) => i == 0 ? p with { Masked = true } : p)… |
| 64 | assignment | 값을 대상에 대입합니다: var (f, c) = CorrectionFixture() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CorrectionFixture() |
| 65 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Points = f.Source.Points.Select((p, i) => i == 0 ? p with { Masked = true } : p).ToArray() } |
| 65 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Select((p, i) => i == 0 ? p with { Masked = true } : p).ToArray() |
| 65 | assignment | 값을 대상에 대입합니다: Masked = true |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select((p, i) => i == 0 ? p with { Masked = true } : p).ToArray() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select((p, i) => i == 0 ? p with { Masked = true } : p) |
| 65 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 0 ? p with { Masked = true } : p |
| 66 | await | 비동기 완료를 기다립니다: await Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Do(c, EN_MANUAL_INSPECTION_UI_ACTION.LoadCurrentRecipe) |
| 67 | local-declaration | 지역 변수를 선언합니다: var p = c.Snapshot.Points[0]; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: p = c.Snapshot.Points[0] |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.HasAppliedOffset && !p.HasMeasurementHistory && !p.UsesAppliedMeasurement && p.MeasurementXUm is null && p.AppliedLevel is null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CorrectionFixture` · L72–83

[tests/ManualInspection/ControllerHarness/CoverageCases.cs:72–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/CoverageCases.cs#L72-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) Program.CorrectionFixture() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (Program.FakeBackend, Drilling.UI.Menu.Menus.CManualInspectionController) |
| 소속 타입 | source:tests/ManualInspection/ControllerHarness/CoverageCases.cs:191:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", ErrorXUm = null, ErrorYUm = null, OriginalMeasurement = null, MeasurementVersion = 0 }).ToArray | unresolved | None |
| 77 | f.Source.Points.Select | unresolved | None |
| 79 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 79 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 79 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 79 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 80 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet(System.Collections.Generic.IEnumerable<string>, System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | assignment | 값을 대상에 대입합니다: var (f, c) = Fixture() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 75 | assignment | 값을 대상에 대입합니다: f.Source = f.Source with { Points = f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", ErrorXUm = null, ErrorYUm = null, OriginalMeasurement = null, MeasurementVersion = 0 }).ToArray(), Values = new Dictio |
| 77 | assignment | 값을 대상에 대입합니다: Judge = "UNMEASURED" |
| 77 | assignment | 값을 대상에 대입합니다: Source = "KEPT" |
| 77 | assignment | 값을 대상에 대입합니다: ErrorXUm = null |
| 77 | assignment | 값을 대상에 대입합니다: Points = f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", ErrorXUm = null, ErrorYUm = null, OriginalMeasurement = null, MeasurementVersion = 0 }).ToArray() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", ErrorXUm = null, ErrorYUm = null, OriginalMeasurement = null, MeasurementVersion = 0 }).ToArray() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Source.Points.Select(p => p with { Judge = "UNMEASURED", Source = "KEPT", ErrorXUm = null, ErrorYUm = null, OriginalMeasurement = null, MeasurementVersion = 0 }) |
| 78 | assignment | 값을 대상에 대입합니다: ErrorYUm = null |
| 78 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 78 | assignment | 값을 대상에 대입합니다: MeasurementVersion = 0 |
| 79 | assignment | 값을 대상에 대입합니다: Values = new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(7, -2), ["P2"] = new(0, 0), ["P3"] = new(12, 0) } |
| 79 | assignment | 값을 대상에 대입합니다: ["P1"] = new(7, -2) |
| 79 | assignment | 값을 대상에 대입합니다: ["P2"] = new(0, 0) |
| 79 | assignment | 값을 대상에 대입합니다: ["P3"] = new(12, 0) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET> { ["P1"] = new(7, -2), ["P2"] = new(0, 0), ["P3"] = new(12, 0) } |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7, -2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(12, 0) |
| 80 | assignment | 값을 대상에 대입합니다: AppliedOffsetKeys = new HashSet<string>(["P1", "P2", "P3"], StringComparer.Ordinal) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>(["P1", "P2", "P3"], StringComparer.Ordinal) |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return (f, c); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ControllerHarness/CoverageCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
