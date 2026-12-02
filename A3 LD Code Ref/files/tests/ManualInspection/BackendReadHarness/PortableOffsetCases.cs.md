# tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 63d4d19c07bd9b2cfc9098d04e4ced93f67aabbf8c04e4870f136621687b42c0 |
| 파일 분류 | code |
| 원본 크기/행 | 14,529 bytes / 118 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/1d43dfb724c71f8bfebb.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–118 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunPortableOffsetChecks | MethodDeclaration | L12–117 | System.Threading.Tasks.Task Program.RunPortableOffsetChecks() |
| ProtectedFixture | LocalFunctionStatement | L14–15 | Program.Fixture ProtectedFixture() |
| All | LocalFunctionStatement | L16–16 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> All(Drilling.UI.Menu.Menus.CManualInspectionSource, double, double) |
| Bytes | LocalFunctionStatement | L17–17 | byte[] Bytes(string) |
| Params | LocalFunctionStatement | L18–18 | System.Collections.Generic.Dictionary<string, string> Params(Program.Fixture) |
| WorkingRows | LocalFunctionStatement | L19–20 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> WorkingRows(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool) |
| Export | LocalFunctionStatement | L21–25 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource Source, string Path, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Bundle)> Export(bool) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunPortableOffsetChecks` · L12–117

[tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:12–117](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L12-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunPortableOffsetChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:249:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | Check | candidate | OverloadResolutionFailure |
| 28 | ProtectedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 28 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 29 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 29 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Bytes | candidate | OverloadResolutionFailure |
| 29 | Bytes | candidate | OverloadResolutionFailure |
| 29 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 30 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 30 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 30 | package.ReviewRows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | Bytes(one.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 31 | Bytes | candidate | OverloadResolutionFailure |
| 31 | Bytes(two.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 31 | Bytes | candidate | OverloadResolutionFailure |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 33 | Check | candidate | OverloadResolutionFailure |
| 35 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | b.ProtectedParameters.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 37 | Params | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | CReviewOffsetData.ApplyToParameters | candidate | OverloadResolutionFailure |
| 37 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 37 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 38 | True | candidate | OverloadResolutionFailure |
| 39 | b.FinalCoordinates.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT, bool>) |
| 39 | True | candidate | OverloadResolutionFailure |
| 41 | Check | candidate | OverloadResolutionFailure |
| 43 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 43 | Bytes | candidate | OverloadResolutionFailure |
| 43 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Text.Json.JsonSerializerOptions?) |
| 43 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_SYSTEM_PARAMETER[]>(Drilling.Common.Managers.ST_SYSTEM_PARAMETER[], System.Text.Json.JsonSerializerOptions?) |
| 43 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 44 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | All | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 44 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | after.ReviewRows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | after.ProtectedParameters.OrderBy(p=>p.Key).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.SequenceEqual<System.Collections.Generic.KeyValuePair<string, string>>(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 45 | after.ProtectedParameters.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.OrderBy<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>) |
| 45 | before.ProtectedParameters.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.OrderBy<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>) |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Text.Json.JsonSerializerOptions?) |
| 46 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_SYSTEM_PARAMETER[]>(Drilling.Common.Managers.ST_SYSTEM_PARAMETER[], System.Text.Json.JsonSerializerOptions?) |
| 46 | Bytes(saved.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 46 | Bytes | candidate | OverloadResolutionFailure |
| 47 | before.FinalCoordinates.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT, bool>) |
| 47 | after.FinalCoordinates.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT, bool>) |
| 48 | True | candidate | OverloadResolutionFailure |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | Math.Abs | resolved | double System.Math.Abs(double) |
| 51 | Check | candidate | OverloadResolutionFailure |
| 53 | ProtectedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 53 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Bytes | candidate | OverloadResolutionFailure |
| 53 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | WorkingRows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | All | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | rows.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.All<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 54 | rows.Values.Any | candidate | OverloadResolutionFailure |
| 55 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 55 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 56 | f.Offsets.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 56 | rows.Values.ToArray | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.ToArray<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>() |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | Bytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 57 | Bytes | candidate | OverloadResolutionFailure |
| 57 | next.Rows.All | unresolved | None |
| 59 | Check | candidate | OverloadResolutionFailure |
| 61 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 61 | Bytes | candidate | OverloadResolutionFailure |
| 61 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_SYSTEM_PARAMETER[]>(Drilling.Common.Managers.ST_SYSTEM_PARAMETER[], System.Text.Json.JsonSerializerOptions?) |
| 61 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Text.Json.JsonSerializerOptions?) |
| 62 | b.ReviewRows.Select(r=>r with{XMm=.012,YMm=-.007,IsMeasurementOffsetInitialized=false,MeasurementInitializedAt=null}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>() |
| 62 | b.ReviewRows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>) |
| 62 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 62 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 62 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 63 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | imported.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 63 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 64 | True | candidate | OverloadResolutionFailure |
| 64 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_SYSTEM_PARAMETER[]>(Drilling.Common.Managers.ST_SYSTEM_PARAMETER[], System.Text.Json.JsonSerializerOptions?) |
| 64 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Text.Json.JsonSerializerOptions?) |
| 64 | Bytes(active.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 64 | Bytes | candidate | OverloadResolutionFailure |
| 64 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 66 | Check | candidate | OverloadResolutionFailure |
| 68 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | b.Points.Skip(1).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>() |
| 68 | b.Points.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.Skip<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>(int) |
| 68 | b.Points.Select((p,i)=>i==0?p with{XMm=p.XMm+.001}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>() |
| 68 | b.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>) |
| 68 | b.Points.Select((p,i)=>i==0?p with{Masked=!p.Masked}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>() |
| 68 | b.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>) |
| 69 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 69 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE>(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE, System.Text.Json.JsonSerializerOptions?) |
| 69 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 69 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Check | candidate | OverloadResolutionFailure |
| 73 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | b.ReviewRows.Skip(1).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>() |
| 73 | b.ReviewRows.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Skip<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(int) |
| 73 | b.ReviewRows.Concat([b.ReviewRows[0]]).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>() |
| 73 | b.ReviewRows.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Concat<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>) |
| 73 | b.ReviewRows.Concat([new ST_MANUAL_OFFSET_BUNDLE_ROW(99,"Z99",0,0)]).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>() |
| 73 | b.ReviewRows.Concat | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Concat<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>) |
| 73 | new ST_MANUAL_OFFSET_BUNDLE_ROW | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW.ST_MANUAL_OFFSET_BUNDLE_ROW(int, string, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:42 |
| 73 | b.ReviewRows.Select((r,i)=>i==0?r with{XMm=double.NaN}:r).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>() |
| 73 | b.ReviewRows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>) |
| 74 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 74 | CManualInspectionOffsetBundle.Validate | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Validate(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:118 |
| 76 | Check | candidate | OverloadResolutionFailure |
| 78 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 79 | json.Replace | resolved | string string.Replace(string, string?) |
| 79 | json.Replace("{","{\"unexpected\":1,",StringComparison.Ordinal).Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 79 | json.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 79 | json.Replace | resolved | string string.Replace(string, string?) |
| 80 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 80 | new Exception | resolved | System.Exception.Exception(string?) |
| 82 | Check | candidate | OverloadResolutionFailure |
| 84 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 84 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 84 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 84 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 85 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Check | candidate | OverloadResolutionFailure |
| 89 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW(int, string, double, double, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:50 |
| 89 | b.FinalCoordinates.Select(r=>r with{ScannerGxMm=100000,CombinedScannerOffsetXmm=999999}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>() |
| 89 | b.FinalCoordinates.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_SHOT>) |
| 90 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 90 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 90 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | imported.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.All<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 91 | (await f.Offsets.LoadLatest("QA")).Rows.Any | unresolved | None |
| 91 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 93 | Check | candidate | OverloadResolutionFailure |
| 95 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 95 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 98 | Check | candidate | OverloadResolutionFailure |
| 100 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 100 | p.Key.LastIndexOf | resolved | int string.LastIndexOf(char) |
| 100 | s.Points.Select(p=>p.Key).Concat(extra).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 100 | s.Points.Select(p=>p.Key).Concat | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Concat<string>(System.Collections.Generic.IEnumerable<string>) |
| 100 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 100 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | grown.Points.GroupBy(p=>p.OffsetKey).All | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>.All<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>>(System.Func<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, bool>) |
| 101 | grown.Points.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.GroupBy<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 101 | g.Select(p=>loaded[p.Key]).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>() |
| 101 | g.Select(p=>loaded[p.Key]).Distinct | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Distinct<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>() |
| 101 | g.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 102 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 102 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 103 | typeof(CManualInspectionBackend).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 104 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 104 | typeof(CManualInspectionBackend).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 105 | True | candidate | OverloadResolutionFailure |
| 105 | shrunk.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.All<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 107 | Check | candidate | OverloadResolutionFailure |
| 109 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | first.Key.LastIndexOf | resolved | int string.LastIndexOf(char) |
| 110 | b.Points.Select((p,i)=>i==0?forged:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>() |
| 110 | b.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>) |
| 110 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 110 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 110 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Check | candidate | OverloadResolutionFailure |
| 114 | Export | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | b.ReviewRows.Skip(1).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>() |
| 114 | b.ReviewRows.Skip | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Skip<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(int) |
| 114 | b.Points.Where(p=>p.CellNo!=row.CellNo&#124;&#124;p.ShotId!=row.ShotId).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>() |
| 114 | b.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_POINT, bool>) |
| 115 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 115 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 115 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | await | 비동기 완료를 기다립니다: await Check("portable_offset_exports_latest_absolute_map_once_instead_of_summing_history",async()=> { var f=ProtectedFixture();var one=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002){IsDesignCoordinate=true}]);await Task.Delay |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_offset_exports_latest_absolute_map_once_instead_of_summing_history",async()=> { var f=ProtectedFixture();var one=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002){IsDesignCoordinate=true}]);await Task.D… |
| 28 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 28 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002){IsDesignCoordinate=true}]) |
| 28 | await | 비동기 완료를 기다립니다: await Task.Delay(2) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ProtectedFixture() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002){IsDesignCoordinate=true}]) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,.002){IsDesignCoordinate=true} |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(2) |
| 28 | local-declaration | 지역 변수를 선언합니다: var f=ProtectedFixture(); |
| 28 | local-declaration | 지역 변수를 선언합니다: var one=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002){IsDesignCoordinate=true}]); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: f=ProtectedFixture() |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: one=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,.002){IsDesignCoordinate=true}]) |
| 29 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 29 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true}]) |
| 29 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true}]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.004,-.005){IsDesignCoordinate=true} |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(one.FilePath) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(two.FilePath) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"portable.json") |
| 29 | local-declaration | 지역 변수를 선언합니다: var two=await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true}]); |
| 29 | local-declaration | 지역 변수를 선언합니다: var a=Bytes(one.FilePath); |
| 29 | local-declaration | 지역 변수를 선언합니다: var b=Bytes(two.FilePath); |
| 29 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 29 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"portable.json"); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: two=await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true}]) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: a=Bytes(one.FilePath) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: b=Bytes(two.FilePath) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"portable.json") |
| 30 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 30 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: package.ReviewRows.Single(r=>r.CellNo==1&&r.ShotId=="A1") |
| 30 | local-declaration | 지역 변수를 선언합니다: var package=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 30 | local-declaration | 지역 변수를 선언합니다: var row=package.ReviewRows.Single(r=>r.CellNo==1&&r.ShotId=="A1"); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: package=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: row=package.ReviewRows.Single(r=>r.CellNo==1&&r.ShotId=="A1") |
| 31 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.XMm==.004&&row.YMm==-.005&&Bytes(one.FilePath).SequenceEqual(a)&&Bytes(two.FilePath).SequenceEqual(b)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(one.FilePath).SequenceEqual(a) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(one.FilePath) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(two.FilePath).SequenceEqual(b) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(two.FilePath) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==two.FilePath) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 33 | await | 비동기 완료를 기다립니다: await Check("portable_offset_includes_protected_reference_only_and_exact_planner_coordinates",async()=> { var(f,s,_,b)=await Export();True(b.SchemaVersion==CManualInspectionOffsetBundle.Schema&&b.ProgramVersion=="11.25.1"&&b.Revie |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_offset_includes_protected_reference_only_and_exact_planner_coordinates",async()=> { var(f,s,_,b)=await Export();True(b.SchemaVersion==CManualInspectionOffsetBundle.Schema&&b.ProgramVersion=="11.25.1"&&b.R… |
| 35 | assignment | 값을 대상에 대입합니다: var(f,s,_,b)=await Export() |
| 35 | await | 비동기 완료를 기다립니다: await Export() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.SchemaVersion==CManualInspectionOffsetBundle.Schema&&b.ProgramVersion=="11.25.1"&&b.ReviewCoordinateSpace=="DESIGN"&&b.ReviewUnit=="mm"&&b.FinalCoordinateSpace=="SCANNER"&&b.FinalCoordinateUnit=="mm") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.ProtectedSnapshotPolicy==CManualInspectionOffsetBundle.ReferenceOnly&&b.ProtectedParameters["H01_DEFAULT_OFFSET_X"]=="0.025"&&b.ProtectedParameters["H01_FIRST_BEAM_OFFSET_X"]=="0.012"&&b.ProtectedParameters["CELL1… |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ProtectedParameters.ContainsKey("TEST_PASSWORD") |
| 37 | assignment | 값을 대상에 대입합니다: p[setting.Key]=setting.Value |
| 37 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Params(f) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ApplyToParameters(p,await f.Offsets.LoadLatest("QA")) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(p) |
| 37 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in f.SettingRows) |
| 37 | local-declaration | 지역 변수를 선언합니다: var p=Params(f); |
| 37 | local-declaration | 지역 변수를 선언합니다: var plan=CShotCoordinatePlanBuilder.Build(p); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: p=Params(f) |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: plan=CShotCoordinatePlanBuilder.Build(p) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.FinalCoordinates.Count==plan.Shots.Count&&b.Points.Count==s.Points.Count) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.FinalCoordinates.Single(c=>c.CellNo==shot.CellNo&&c.ShotNo==shot.CellShotNo) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(x.ScannerGxMm==shot.ScannerGx&&x.ScannerGyMm==shot.ScannerGy&&x.CombinedScannerOffsetXmm==shot.FinalScannerOffsetX&&x.CombinedScannerOffsetYmm==shot.FinalScannerOffsetY&&x.EncoderWaitPosition==shot.EncoderWaitPositi… |
| 39 | foreach | 컬렉션 요소를 순회합니다: foreach (var shot in plan.Shots) |
| 39 | local-declaration | 지역 변수를 선언합니다: var x=b.FinalCoordinates.Single(c=>c.CellNo==shot.CellNo&&c.ShotNo==shot.CellShotNo); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: x=b.FinalCoordinates.Single(c=>c.CellNo==shot.CellNo&&c.ShotNo==shot.CellShotNo) |
| 41 | await | 비동기 완료를 기다립니다: await Check("portable_init_zeroes_measurement_map_but_preserves_protected_contributions_and_source_files",async()=> { var(f,s,_,before)=await Export();var saved=await f.Offsets.LoadLatest("QA");var bytes=Bytes(saved.FilePath);var  |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_init_zeroes_measurement_map_but_preserves_protected_contributions_and_source_files",async()=> { var(f,s,_,before)=await Export();var saved=await f.Offsets.LoadLatest("QA");var bytes=Bytes(saved.FilePath);… |
| 43 | assignment | 값을 대상에 대입합니다: var(f,s,_,before)=await Export() |
| 43 | await | 비동기 완료를 기다립니다: await Export() |
| 43 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(saved.FilePath) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.Recipe) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.SettingRows) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"init.json") |
| 43 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.LoadLatest("QA"); |
| 43 | local-declaration | 지역 변수를 선언합니다: var bytes=Bytes(saved.FilePath); |
| 43 | local-declaration | 지역 변수를 선언합니다: var recipe=JsonSerializer.Serialize(f.Recipe); |
| 43 | local-declaration | 지역 변수를 선언합니다: var settings=JsonSerializer.Serialize(f.SettingRows); |
| 43 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"init.json"); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.LoadLatest("QA") |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: bytes=Bytes(saved.FilePath) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: recipe=JsonSerializer.Serialize(f.Recipe) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: settings=JsonSerializer.Serialize(f.SettingRows) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"init.json") |
| 44 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(s,All(s,0,0),path,true,true,default) |
| 44 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,All(s,0,0),path,true,true,default) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: All(s,0,0) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 44 | local-declaration | 지역 변수를 선언합니다: var after=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: after=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(after.IsDraft&&after.InitializeAllReviewRows&&after.ReviewRows.All(r=>r.XMm==0&&r.YMm==0)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: after.ReviewRows.All(r=>r.XMm==0&&r.YMm==0) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(after.ProtectedParameters.OrderBy(p=>p.Key).SequenceEqual(before.ProtectedParameters.OrderBy(p=>p.Key))) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: after.ProtectedParameters.OrderBy(p=>p.Key).SequenceEqual(before.ProtectedParameters.OrderBy(p=>p.Key)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: after.ProtectedParameters.OrderBy(p=>p.Key) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.ProtectedParameters.OrderBy(p=>p.Key) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(JsonSerializer.Serialize(f.Recipe)==recipe&&JsonSerializer.Serialize(f.SettingRows)==settings&&Bytes(saved.FilePath).SequenceEqual(bytes)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.Recipe) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.SettingRows) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(saved.FilePath).SequenceEqual(bytes) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(saved.FilePath) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.FinalCoordinates.First(c=>c.CellNo==1&&c.ShotNo==1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: after.FinalCoordinates.Single(c=>c.CellNo==1&&c.ShotNo==1) |
| 47 | local-declaration | 지역 변수를 선언합니다: var old=before.FinalCoordinates.First(c=>c.CellNo==1&&c.ShotNo==1); |
| 47 | local-declaration | 지역 변수를 선언합니다: var now=after.FinalCoordinates.Single(c=>c.CellNo==1&&c.ShotNo==1); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: old=before.FinalCoordinates.First(c=>c.CellNo==1&&c.ShotNo==1) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: now=after.FinalCoordinates.Single(c=>c.CellNo==1&&c.ShotNo==1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(now.DefaultRecipeOffsetXmm==old.DefaultRecipeOffsetXmm&&now.FirstBeamRecipeOffsetXmm==old.FirstBeamRecipeOffsetXmm&&now.DistortionDesignOffsetXmm==old.DistortionDesignOffsetXmm&&now.RecipeScannerOffsetXmm==old.Recip… |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(now.ReviewScannerOffsetXmm==0&&now.ReviewScannerOffsetYmm==0&&Math.Abs(now.CombinedScannerOffsetXmm)>0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(now.CombinedScannerOffsetXmm) |
| 51 | await | 비동기 완료를 기다립니다: await Check("portable_init_clears_hidden_historical_rows_and_writer_keeps_old_csv_bytes",async()=> { var f=ProtectedFixture();var old=await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(99,"Z99",.13,- |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_init_clears_hidden_historical_rows_and_writer_keeps_old_csv_bytes",async()=> { var f=ProtectedFixture();var old=await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(99,"Z99",.… |
| 53 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 53 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=false |
| 53 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(99,"Z99",.13,-.17){IsDesignCoordinate=false}]) |
| 53 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ProtectedFixture() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(99,"Z99",.13,-.17){IsDesignCoordinate=false}]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.004,-.005){IsDesignCoordinate=true} |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"Z99",.13,-.17){IsDesignCoordinate=false} |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(old.FilePath) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WorkingRows(f,s,All(s,0,0),true) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: All(s,0,0) |
| 53 | local-declaration | 지역 변수를 선언합니다: var f=ProtectedFixture(); |
| 53 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(99,"Z99",.13,-.17){IsDesignCoordinate=false}]); |
| 53 | local-declaration | 지역 변수를 선언합니다: var bytes=Bytes(old.FilePath); |
| 53 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 53 | local-declaration | 지역 변수를 선언합니다: var rows=WorkingRows(f,s,All(s,0,0),true); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: f=ProtectedFixture() |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(99,"Z99",.13,-.17){IsDesignCoordinate=false}]) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: bytes=Bytes(old.FilePath) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: rows=WorkingRows(f,s,All(s,0,0),true) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rows.Values.All(r=>r.ReviewOffsetX==0&&r.ReviewOffsetY==0)&&rows.Values.Any(r=>r.CellId==99&&r.ShotId=="Z99"&&!r.IsDesignCoordinate)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.All(r=>r.ReviewOffsetX==0&&r.ReviewOffsetY==0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.Any(r=>r.CellId==99&&r.ShotId=="Z99"&&!r.IsDesignCoordinate) |
| 55 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(identity,"{\"operation\":\"synthetic init\"}") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"synthetic-init-save.json") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(identity,"{\"operation\":\"synthetic init\"}") |
| 55 | local-declaration | 지역 변수를 선언합니다: var identity=Path.Combine(f.Root,"synthetic-init-save.json"); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: identity=Path.Combine(f.Root,"synthetic-init-save.json") |
| 56 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNewIfUnchanged("QA",old.FilePath,rows.Values.ToArray(),identity,expectedLatestContentSha256:old.ContentSha256) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewIfUnchanged("QA",old.FilePath,rows.Values.ToArray(),identity,expectedLatestContentSha256:old.ContentSha256) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Values.ToArray() |
| 56 | local-declaration | 지역 변수를 선언합니다: var next=await f.Offsets.SaveNewIfUnchanged("QA",old.FilePath,rows.Values.ToArray(),identity,expectedLatestContentSha256:old.ContentSha256); |
| 56 | variable-initializer | 변수의 초기값을 지정합니다: next=await f.Offsets.SaveNewIfUnchanged("QA",old.FilePath,rows.Values.ToArray(),identity,expectedLatestContentSha256:old.ContentSha256) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.FilePath!=old.FilePath&&Bytes(old.FilePath).SequenceEqual(bytes)&&next.Rows.All(r=>r.ReviewOffsetX==0&&r.ReviewOffsetY==0)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(old.FilePath).SequenceEqual(bytes) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(old.FilePath) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Rows.All(r=>r.ReviewOffsetX==0&&r.ReviewOffsetY==0) |
| 59 | await | 비동기 완료를 기다립니다: await Check("portable_import_returns_absolute_values_without_saving_or_overwriting_protected_reference",async()=> { var(f,s,path,b)=await Export();var active=await f.Offsets.LoadLatest("QA");var bytes=Bytes(active.FilePath);var se |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_import_returns_absolute_values_without_saving_or_overwriting_protected_reference",async()=> { var(f,s,path,b)=await Export();var active=await f.Offsets.LoadLatest("QA");var bytes=Bytes(active.FilePath);va… |
| 61 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await Export() |
| 61 | await | 비동기 완료를 기다립니다: await Export() |
| 61 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(active.FilePath) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.SettingRows) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.Recipe) |
| 61 | local-declaration | 지역 변수를 선언합니다: var active=await f.Offsets.LoadLatest("QA"); |
| 61 | local-declaration | 지역 변수를 선언합니다: var bytes=Bytes(active.FilePath); |
| 61 | local-declaration | 지역 변수를 선언합니다: var settings=JsonSerializer.Serialize(f.SettingRows); |
| 61 | local-declaration | 지역 변수를 선언합니다: var recipe=JsonSerializer.Serialize(f.Recipe); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: active=await f.Offsets.LoadLatest("QA") |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: bytes=Bytes(active.FilePath) |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: settings=JsonSerializer.Serialize(f.SettingRows) |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: recipe=JsonSerializer.Serialize(f.Recipe) |
| 62 | assignment | 값을 대상에 대입합니다: ReviewRows=b.ReviewRows.Select(r=>r with{XMm=.012,YMm=-.007,IsMeasurementOffsetInitialized=false,MeasurementInitializedAt=null}).ToArray() |
| 62 | assignment | 값을 대상에 대입합니다: XMm=.012 |
| 62 | assignment | 값을 대상에 대입합니다: YMm=-.007 |
| 62 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 62 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=null |
| 62 | assignment | 값을 대상에 대입합니다: ProtectedParameters=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","999"}} |
| 62 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(changed)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Select(r=>r with{XMm=.012,YMm=-.007,IsMeasurementOffsetInitialized=false,MeasurementInitializedAt=null}).ToArray() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Select(r=>r with{XMm=.012,YMm=-.007,IsMeasurementOffsetInitialized=false,MeasurementInitializedAt=null}) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","999"}} |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(changed)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(changed) |
| 62 | local-declaration | 지역 변수를 선언합니다: var changed=b with{ReviewRows=b.ReviewRows.Select(r=>r with{XMm=.012,YMm=-.007,IsMeasurementOffsetInitialized=false,MeasurementInitializedAt=null}).ToArray(),ProtectedParameters=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: changed=b with{ReviewRows=b.ReviewRows.Select(r=>r with{XMm=.012,YMm=-.007,IsMeasurementOffsetInitialized=false,MeasurementInitializedAt=null}).ToArray(),ProtectedParameters=new Dictionary<string,string>{{"H01_DEFAULT_OFFSET_X","9 |
| 63 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(imported.Count==s.Points.Count&&imported.Values.All(v=>v==new ST_MANUAL_OFFSET(12,-7))) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: imported.Values.All(v=>v==new ST_MANUAL_OFFSET(12,-7)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(12,-7) |
| 63 | local-declaration | 지역 변수를 선언합니다: var imported=await f.Backend.ImportOffsetBundleAsync(s,path,default); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: imported=await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 64 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(JsonSerializer.Serialize(f.SettingRows)==settings&&JsonSerializer.Serialize(f.Recipe)==recipe&&Bytes(active.FilePath).SequenceEqual(bytes)&&(await f.Offsets.LoadLatest("QA")).FilePath==active.FilePath) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.SettingRows) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.Recipe) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(active.FilePath).SequenceEqual(bytes) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Bytes(active.FilePath) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 66 | await | 비동기 완료를 기다립니다: await Check("portable_import_rejects_recipe_coordinate_geometry_and_mask_mismatch",async()=> { var(f,s,path,b)=await Export();foreach(var changed in new[]{b with{RecipeId="OTHER"},b with{CoordinateSignature="OTHER"},b with{Points= |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_import_rejects_recipe_coordinate_geometry_and_mask_mismatch",async()=> { var(f,s,path,b)=await Export();foreach(var changed in new[]{b with{RecipeId="OTHER"},b with{CoordinateSignature="OTHER"},b with{Poi… |
| 68 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await Export() |
| 68 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 68 | assignment | 값을 대상에 대입합니다: CoordinateSignature="OTHER" |
| 68 | assignment | 값을 대상에 대입합니다: Points=b.Points.Skip(1).ToArray() |
| 68 | assignment | 값을 대상에 대입합니다: Points=b.Points.Select((p,i)=>i==0?p with{XMm=p.XMm+.001}:p).ToArray() |
| 68 | assignment | 값을 대상에 대입합니다: XMm=p.XMm+.001 |
| 68 | assignment | 값을 대상에 대입합니다: Points=b.Points.Select((p,i)=>i==0?p with{Masked=!p.Masked}:p).ToArray() |
| 68 | assignment | 값을 대상에 대입합니다: Masked=!p.Masked |
| 68 | await | 비동기 완료를 기다립니다: await Export() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Skip(1).ToArray() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Skip(1) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Select((p,i)=>i==0?p with{XMm=p.XMm+.001}:p).ToArray() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Select((p,i)=>i==0?p with{XMm=p.XMm+.001}:p) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Select((p,i)=>i==0?p with{Masked=!p.Masked}:p).ToArray() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Select((p,i)=>i==0?p with{Masked=!p.Masked}:p) |
| 68 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==0?p with{XMm=p.XMm+.001}:p |
| 68 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==0?p with{Masked=!p.Masked}:p |
| 68 | foreach | 컬렉션 요소를 순회합니다: foreach (var changed in new[]{b with{RecipeId="OTHER"},b with{CoordinateSignature="OTHER"},b with{Points=b.Points.Skip(1).ToArray()},b with{Points=b.Points.Select((p,i)=>i==0?p with{XMm=p.XMm+.001}:p).ToArray()},b with{Points=b.Po |
| 69 | assignment | 값을 대상에 대입합니다: PropertyNamingPolicy=JsonNamingPolicy.CamelCase |
| 69 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,JsonSerializer.Serialize(changed,new JsonSerializerOptions{PropertyNamingPolicy=JsonNamingPolicy.CamelCase})) |
| 69 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,JsonSerializer.Serialize(changed,new JsonSerializerOptions{PropertyNamingPolicy=JsonNamingPolicy.CamelCase})) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(changed,new JsonSerializerOptions{PropertyNamingPolicy=JsonNamingPolicy.CamelCase}) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{PropertyNamingPolicy=JsonNamingPolicy.CamelCase} |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 71 | await | 비동기 완료를 기다립니다: await Check("portable_import_rejects_partial_duplicate_unknown_and_nonfinite_rows",async()=> { var(_,_,_,b)=await Export();foreach(var changed in new[]{b with{ReviewRows=b.ReviewRows.Skip(1).ToArray()},b with{ReviewRows=b.ReviewRo |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_import_rejects_partial_duplicate_unknown_and_nonfinite_rows",async()=> { var(_,_,_,b)=await Export();foreach(var changed in new[]{b with{ReviewRows=b.ReviewRows.Skip(1).ToArray()},b with{ReviewRows=b.Revi… |
| 73 | assignment | 값을 대상에 대입합니다: var(_,_,_,b)=await Export() |
| 73 | assignment | 값을 대상에 대입합니다: ReviewRows=b.ReviewRows.Skip(1).ToArray() |
| 73 | assignment | 값을 대상에 대입합니다: ReviewRows=b.ReviewRows.Concat([b.ReviewRows[0]]).ToArray() |
| 73 | assignment | 값을 대상에 대입합니다: ReviewRows=b.ReviewRows.Concat([new ST_MANUAL_OFFSET_BUNDLE_ROW(99,"Z99",0,0)]).ToArray() |
| 73 | assignment | 값을 대상에 대입합니다: ReviewRows=b.ReviewRows.Select((r,i)=>i==0?r with{XMm=double.NaN}:r).ToArray() |
| 73 | assignment | 값을 대상에 대입합니다: XMm=double.NaN |
| 73 | await | 비동기 완료를 기다립니다: await Export() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Skip(1).ToArray() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Skip(1) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Concat([b.ReviewRows[0]]).ToArray() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Concat([b.ReviewRows[0]]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Concat([new ST_MANUAL_OFFSET_BUNDLE_ROW(99,"Z99",0,0)]).ToArray() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Concat([new ST_MANUAL_OFFSET_BUNDLE_ROW(99,"Z99",0,0)]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET_BUNDLE_ROW(99,"Z99",0,0) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Select((r,i)=>i==0?r with{XMm=double.NaN}:r).ToArray() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Select((r,i)=>i==0?r with{XMm=double.NaN}:r) |
| 73 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==0?r with{XMm=double.NaN}:r |
| 73 | foreach | 컬렉션 요소를 순회합니다: foreach (var changed in new[]{b with{ReviewRows=b.ReviewRows.Skip(1).ToArray()},b with{ReviewRows=b.ReviewRows.Concat([b.ReviewRows[0]]).ToArray()},b with{ReviewRows=b.ReviewRows.Concat([new ST_MANUAL_OFFSET_BUNDLE_ROW(99,"Z99",0, |
| 74 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>CManualInspectionOffsetBundle.Validate(changed))) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>CManualInspectionOffsetBundle.Validate(changed))) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>CManualInspectionOffsetBundle.Validate(changed)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Validate(changed) |
| 76 | await | 비동기 완료를 기다립니다: await Check("portable_json_rejects_duplicate_unknown_fields_and_unit_changes",async()=> { var(_,_,_,b)=await Export();var json=CManualInspectionOffsetBundle.Serialize(b); foreach(var text in new[]{json.Replace("\"recipeId\": \"QA\ |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_json_rejects_duplicate_unknown_fields_and_unit_changes",async()=> { var(_,_,_,b)=await Export();var json=CManualInspectionOffsetBundle.Serialize(b); foreach(var text in new[]{json.Replace("\"recipeId\": \… |
| 78 | assignment | 값을 대상에 대입합니다: var(_,_,_,b)=await Export() |
| 78 | await | 비동기 완료를 기다립니다: await Export() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(b) |
| 78 | local-declaration | 지역 변수를 선언합니다: var json=CManualInspectionOffsetBundle.Serialize(b); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: json=CManualInspectionOffsetBundle.Serialize(b) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.Replace("\"recipeId\": \"QA\"","\"recipeId\": \"QA\", \"recipeId\": \"QA\"") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.Replace("{","{\"unexpected\":1,",StringComparison.Ordinal).Split('\n') |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.Replace("{","{\"unexpected\":1,",StringComparison.Ordinal) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: json.Replace("\"reviewUnit\": \"mm\"","\"reviewUnit\": \"um\"") |
| 79 | foreach | 컬렉션 요소를 순회합니다: foreach (var text in new[]{json.Replace("\"recipeId\": \"QA\"","\"recipeId\": \"QA\", \"recipeId\": \"QA\""),json.Replace("{","{\"unexpected\":1,",StringComparison.Ordinal).Split('\n')[0],json.Replace("\"reviewUnit\": \"mm\"","\"r |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(text) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Exception("Unexpected valid malformed portable document") |
| 80 | catch | 지정 예외를 처리합니다: catch (InvalidDataException) |
| 80 | catch | 지정 예외를 처리합니다: catch (JsonException) |
| 80 | throw | 예외를 발생/전달합니다: throw new Exception("Unexpected valid malformed portable document"); |
| 80 | try | 예외 처리 범위입니다: try |
| 82 | await | 비동기 완료를 기다립니다: await Check("portable_export_refuses_overwrite_inside_operating_folders_and_non_json_target",async()=> { var(f,s,_,_)=await Export();foreach(var path in new[]{Path.Combine(f.Results.RootPath,"replace.json"),Path.Combine(f.Offsets. |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_export_refuses_overwrite_inside_operating_folders_and_non_json_target",async()=> { var(f,s,_,_)=await Export();foreach(var path in new[]{Path.Combine(f.Results.RootPath,"replace.json"),Path.Combine(f.Offs… |
| 84 | assignment | 값을 대상에 대입합니다: var(f,s,_,_)=await Export() |
| 84 | await | 비동기 완료를 기다립니다: await Export() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Results.RootPath,"replace.json") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Offsets.RootPath,"replace.json") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"replace.json") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"replace.csv") |
| 84 | foreach | 컬렉션 요소를 순회합니다: foreach (var path in new[]{Path.Combine(f.Results.RootPath,"replace.json"),Path.Combine(f.Offsets.RootPath,"replace.json"),Path.Combine(f.Backend.StateDirectory,"replace.json"),Path.Combine(f.Root,"replace.csv")}) |
| 85 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 87 | await | 비동기 완료를 기다립니다: await Check("portable_roundtrip_never_promotes_history_rows_or_scanner_commands_to_active_offsets",async()=> { var(f,s,path,b)=await Export();var changed=b with{RetainedHistoricalRows=[new(99,"Z99",777,-888,false)],FinalCoordinate |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_roundtrip_never_promotes_history_rows_or_scanner_commands_to_active_offsets",async()=> { var(f,s,path,b)=await Export();var changed=b with{RetainedHistoricalRows=[new(99,"Z99",777,-888,false)],FinalCoordi… |
| 89 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await Export() |
| 89 | assignment | 값을 대상에 대입합니다: RetainedHistoricalRows=[new(99,"Z99",777,-888,false)] |
| 89 | assignment | 값을 대상에 대입합니다: FinalCoordinates=b.FinalCoordinates.Select(r=>r with{ScannerGxMm=100000,CombinedScannerOffsetXmm=999999}).ToArray() |
| 89 | assignment | 값을 대상에 대입합니다: ScannerGxMm=100000 |
| 89 | assignment | 값을 대상에 대입합니다: CombinedScannerOffsetXmm=999999 |
| 89 | await | 비동기 완료를 기다립니다: await Export() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"Z99",777,-888,false) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.FinalCoordinates.Select(r=>r with{ScannerGxMm=100000,CombinedScannerOffsetXmm=999999}).ToArray() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.FinalCoordinates.Select(r=>r with{ScannerGxMm=100000,CombinedScannerOffsetXmm=999999}) |
| 89 | local-declaration | 지역 변수를 선언합니다: var changed=b with{RetainedHistoricalRows=[new(99,"Z99",777,-888,false)],FinalCoordinates=b.FinalCoordinates.Select(r=>r with{ScannerGxMm=100000,CombinedScannerOffsetXmm=999999}).ToArray()}; |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: changed=b with{RetainedHistoricalRows=[new(99,"Z99",777,-888,false)],FinalCoordinates=b.FinalCoordinates.Select(r=>r with{ScannerGxMm=100000,CombinedScannerOffsetXmm=999999}).ToArray()} |
| 90 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(changed)) |
| 90 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(changed)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(changed) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 90 | local-declaration | 지역 변수를 선언합니다: var imported=await f.Backend.ImportOffsetBundleAsync(s,path,default); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: imported=await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 91 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(imported.Count==s.Points.Count&&imported.All(p=>p.Value==s.Values[p.Key])&&!(await f.Offsets.LoadLatest("QA")).Rows.Any(r=>r.CellId==99)) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: imported.All(p=>p.Value==s.Values[p.Key]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await f.Offsets.LoadLatest("QA")).Rows.Any(r=>r.CellId==99) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 93 | await | 비동기 완료를 기다립니다: await Check("portable_source_revision_change_is_rechecked_before_import_and_export",async()=> { var(f,s,path,_)=await Export();await f.Offsets.SaveNew("QA",[new(1,"A1",.008,.009){IsDesignCoordinate=true}]); await Reject(()=>f.Back |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_source_revision_change_is_rechecked_before_import_and_export",async()=> { var(f,s,path,_)=await Export();await f.Offsets.SaveNew("QA",[new(1,"A1",.008,.009){IsDesignCoordinate=true}]); await Reject(()=>f.… |
| 95 | assignment | 값을 대상에 대입합니다: var(f,s,path,_)=await Export() |
| 95 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 95 | await | 비동기 완료를 기다립니다: await Export() |
| 95 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.008,.009){IsDesignCoordinate=true}]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.008,.009){IsDesignCoordinate=true}]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.008,.009){IsDesignCoordinate=true} |
| 96 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 96 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ExportOffsetBundleAsync(s,s.Values,Path.Combine(f.Root,"stale.json"),false,false,default)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ExportOffsetBundleAsync(s,s.Values,Path.Combine(f.Root,"stale.json"),false,false,default)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,s.Values,Path.Combine(f.Root,"stale.json"),false,false,default) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"stale.json") |
| 98 | await | 비동기 완료를 기다립니다: await Check("portable_whole_model_rows_expand_and_shrink_displayed_beam_siblings_without_double_accumulation",async()=> { var(f,s,path,_)=await Export();var extra=s.Points.Select(p=>p.Key[..(p.Key.LastIndexOf('/')+1)]+"B1");var ke |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_whole_model_rows_expand_and_shrink_displayed_beam_siblings_without_double_accumulation",async()=> { var(f,s,path,_)=await Export();var extra=s.Points.Select(p=>p.Key[..(p.Key.LastIndexOf('/')+1)]+"B1");va… |
| 100 | assignment | 값을 대상에 대입합니다: var(f,s,path,_)=await Export() |
| 100 | await | 비동기 완료를 기다립니다: await Export() |
| 100 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default,keys) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key[..(p.Key.LastIndexOf('/')+1)]+"B1") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Key.LastIndexOf('/') |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key).Concat(extra).ToArray() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key).Concat(extra) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.Key) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default,keys) |
| 100 | local-declaration | 지역 변수를 선언합니다: var extra=s.Points.Select(p=>p.Key[..(p.Key.LastIndexOf('/')+1)]+"B1"); |
| 100 | local-declaration | 지역 변수를 선언합니다: var keys=s.Points.Select(p=>p.Key).Concat(extra).ToArray(); |
| 100 | local-declaration | 지역 변수를 선언합니다: var grown=await f.Backend.LoadAsync(null,default,keys); |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: extra=s.Points.Select(p=>p.Key[..(p.Key.LastIndexOf('/')+1)]+"B1") |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: keys=s.Points.Select(p=>p.Key).Concat(extra).ToArray() |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: grown=await f.Backend.LoadAsync(null,default,keys) |
| 101 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(grown,path,default) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(grown.Points.Count==s.Points.Count*2) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(grown,path,default) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loaded.Count==grown.Points.Count&&grown.Points.GroupBy(p=>p.OffsetKey).All(g=>g.Select(p=>loaded[p.Key]).Distinct().Count()==1)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grown.Points.GroupBy(p=>p.OffsetKey).All(g=>g.Select(p=>loaded[p.Key]).Distinct().Count()==1) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: grown.Points.GroupBy(p=>p.OffsetKey) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p=>loaded[p.Key]).Distinct().Count() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p=>loaded[p.Key]).Distinct() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Select(p=>loaded[p.Key]) |
| 101 | local-declaration | 지역 변수를 선언합니다: var loaded=await f.Backend.ImportOffsetBundleAsync(grown,path,default); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: loaded=await f.Backend.ImportOffsetBundleAsync(grown,path,default) |
| 102 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(grown,loaded,expandedPath,true,false,default) |
| 102 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"expanded.json") |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(grown,loaded,expandedPath,true,false,default) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 102 | local-declaration | 지역 변수를 선언합니다: var expandedPath=Path.Combine(f.Root,"expanded.json"); |
| 102 | local-declaration | 지역 변수를 선언합니다: var current=await f.Backend.LoadAsync(null,default); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: expandedPath=Path.Combine(f.Root,"expanded.json") |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: current=await f.Backend.LoadAsync(null,default) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue(f.Backend) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance) |
| 103 | local-declaration | 지역 변수를 선언합니다: var beforePlans=((System.Collections.IDictionary)typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue(f.Backend)!).Count; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: beforePlans=((System.Collections.IDictionary)typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue(f.Backend)!).Count |
| 104 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(current,expandedPath,default) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(current,expandedPath,default) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue(f.Backend) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance) |
| 104 | local-declaration | 지역 변수를 선언합니다: var shrunk=await f.Backend.ImportOffsetBundleAsync(current,expandedPath,default); |
| 104 | local-declaration | 지역 변수를 선언합니다: var afterPlans=((System.Collections.IDictionary)typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue(f.Backend)!).Count; |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: shrunk=await f.Backend.ImportOffsetBundleAsync(current,expandedPath,default) |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: afterPlans=((System.Collections.IDictionary)typeof(CManualInspectionBackend).GetField("_plans",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.GetValue(f.Backend)!).Count |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(shrunk.Count==s.Points.Count&&shrunk.All(p=>p.Value==s.Values[p.Key])&&beforePlans==afterPlans) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shrunk.All(p=>p.Value==s.Values[p.Key]) |
| 107 | await | 비동기 완료를 기다립니다: await Check("portable_extra_beam_must_match_real_recipe_beam_range_key_head_and_geometry",async()=> { var(f,s,path,b)=await Export();var first=b.Points[0];foreach(var forged in new[]{first with{Key=first.Key[..(first.Key.LastIndex |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_extra_beam_must_match_real_recipe_beam_range_key_head_and_geometry",async()=> { var(f,s,path,b)=await Export();var first=b.Points[0];foreach(var forged in new[]{first with{Key=first.Key[..(first.Key.LastI… |
| 109 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await Export() |
| 109 | assignment | 값을 대상에 대입합니다: Key=first.Key[..(first.Key.LastIndexOf('/')+1)]+"B17" |
| 109 | assignment | 값을 대상에 대입합니다: BeamNo=17 |
| 109 | assignment | 값을 대상에 대입합니다: Key=first.Key+"FORGED" |
| 109 | assignment | 값을 대상에 대입합니다: HeadNo=first.HeadNo==1?2:1 |
| 109 | assignment | 값을 대상에 대입합니다: XMm=first.XMm+.01 |
| 109 | await | 비동기 완료를 기다립니다: await Export() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: first.Key.LastIndexOf('/') |
| 109 | conditional-expression | 조건에 따라 결과식을 선택합니다: first.HeadNo==1?2:1 |
| 109 | local-declaration | 지역 변수를 선언합니다: var first=b.Points[0]; |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: first=b.Points[0] |
| 109 | foreach | 컬렉션 요소를 순회합니다: foreach (var forged in new[]{first with{Key=first.Key[..(first.Key.LastIndexOf('/')+1)]+"B17",BeamNo=17},first with{Key=first.Key+"FORGED"},first with{HeadNo=first.HeadNo==1?2:1},first with{XMm=first.XMm+.01}}) |
| 110 | assignment | 값을 대상에 대입합니다: Points=b.Points.Select((p,i)=>i==0?forged:p).ToArray() |
| 110 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(altered)) |
| 110 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Select((p,i)=>i==0?forged:p).ToArray() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Select((p,i)=>i==0?forged:p) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(altered)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(altered) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 110 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==0?forged:p |
| 110 | local-declaration | 지역 변수를 선언합니다: var altered=b with{Points=b.Points.Select((p,i)=>i==0?forged:p).ToArray()}; |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: altered=b with{Points=b.Points.Select((p,i)=>i==0?forged:p).ToArray()} |
| 112 | await | 비동기 완료를 기다립니다: await Check("portable_import_requires_all_model_shot_rows_even_when_display_beam_changes",async()=> { var(f,s,path,b)=await Export();var row=b.ReviewRows[0];var reduced=b with{ReviewRows=b.ReviewRows.Skip(1).ToArray(),Points=b.Poi |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("portable_import_requires_all_model_shot_rows_even_when_display_beam_changes",async()=> { var(f,s,path,b)=await Export();var row=b.ReviewRows[0];var reduced=b with{ReviewRows=b.ReviewRows.Skip(1).ToArray(),Points=b… |
| 114 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await Export() |
| 114 | assignment | 값을 대상에 대입합니다: ReviewRows=b.ReviewRows.Skip(1).ToArray() |
| 114 | assignment | 값을 대상에 대입합니다: Points=b.Points.Where(p=>p.CellNo!=row.CellNo&#124;&#124;p.ShotId!=row.ShotId).ToArray() |
| 114 | await | 비동기 완료를 기다립니다: await Export() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Export() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Skip(1).ToArray() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Skip(1) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Where(p=>p.CellNo!=row.CellNo&#124;&#124;p.ShotId!=row.ShotId).ToArray() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Points.Where(p=>p.CellNo!=row.CellNo&#124;&#124;p.ShotId!=row.ShotId) |
| 114 | local-declaration | 지역 변수를 선언합니다: var row=b.ReviewRows[0]; |
| 114 | local-declaration | 지역 변수를 선언합니다: var reduced=b with{ReviewRows=b.ReviewRows.Skip(1).ToArray(),Points=b.Points.Where(p=>p.CellNo!=row.CellNo&#124;&#124;p.ShotId!=row.ShotId).ToArray()}; |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: row=b.ReviewRows[0] |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: reduced=b with{ReviewRows=b.ReviewRows.Skip(1).ToArray(),Points=b.Points.Where(p=>p.CellNo!=row.CellNo&#124;&#124;p.ShotId!=row.ShotId).ToArray()} |
| 115 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(reduced)) |
| 115 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,CManualInspectionOffsetBundle.Serialize(reduced)) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(reduced) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ImportOffsetBundleAsync(s,path,default)) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunPortableOffsetChecks"]
 N0["L37 foreach"]
 M -->|포함| N0
 N1["L39 foreach"]
 M -->|포함| N1
 N2["L68 foreach"]
 M -->|포함| N2
 N3["L73 foreach"]
 M -->|포함| N3
 N4["L79 foreach"]
 M -->|포함| N4
 N5["L80 catch"]
 N4 -->|포함| N5
 N6["L80 catch"]
 N4 -->|포함| N6
 N7["L80 try"]
 N4 -->|포함| N7
 N8["L84 foreach"]
 M -->|포함| N8
 N9["L109 foreach"]
 M -->|포함| N9
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ProtectedFixture` · L14–15

[tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:14–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L14-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.Fixture ProtectedFixture() |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Program.Fixture |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:249:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 15 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_ALIGN_OFFSET_X"]="0.0015" |
| 14 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_ALIGN_OFFSET_Y"]="-0.0025" |
| 14 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_RECIPE_OFFSET_X"]="0.0005" |
| 14 | assignment | 값을 대상에 대입합니다: ["CELL1_A1_RECIPE_OFFSET_Y"]="0.0007" |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["CELL1_A1_ALIGN_OFFSET_X"]="0.0015",["CELL1_A1_ALIGN_OFFSET_Y"]="-0.0025",["CELL1_A1_RECIPE_OFFSET_X"]="0.0005",["CELL1_A1_RECIPE_OFFSET_Y"]="0.0007"} |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new(){["CELL1_A1_ALIGN_OFFSET_X"]="0.0015",["CELL1_A1_ALIGN_OFFSET_Y"]="-0.0025",["CELL1_A1_RECIPE_OFFSET_X"]="0.0005",["CELL1_A1_RECIPE_OFFSET_Y"]="0.0007"}, new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_DEFAULT_OFFS… |
| 15 | assignment | 값을 대상에 대입합니다: ["H01_DEFAULT_OFFSET_X"]="0.025" |
| 15 | assignment | 값을 대상에 대입합니다: ["H01_DEFAULT_OFFSET_Y"]="-0.015" |
| 15 | assignment | 값을 대상에 대입합니다: ["H01_FIRST_BEAM_OFFSET_X"]="0.012" |
| 15 | assignment | 값을 대상에 대입합니다: ["H01_FIRST_BEAM_OFFSET_Y"]="-0.009" |
| 15 | assignment | 값을 대상에 대입합니다: ["REVIEW_TO_HEAD1_GAP_Y"]="1" |
| 15 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_XY_FLIP"]="OFF" |
| 15 | assignment | 값을 대상에 대입합니다: ["TEST_PASSWORD"]="synthetic-placeholder-not-a-credential" |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_DEFAULT_OFFSET_Y"]="-0.015",["H01_FIRST_BEAM_OFFSET_X"]="0.012",["H01_FIRST_BEAM_OFFSET_Y"]="-0.009",["REVIEW_TO_HEAD1_GAP_Y"]="1",["H01_SCANNER_XY_FLIP"]="OFF",["TEST_PASSWOR… |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `All` · L16–16

[tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> All(Drilling.UI.Menu.Menus.CManualInspectionSource, double, double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:249:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | s.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 16 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.ToDictionary(p=>p.Key,_=>new ST_MANUAL_OFFSET(x,y)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(x,y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Bytes` · L17–17

[tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | byte[] Bytes(string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | byte[] |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:249:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Params` · L18–18

[tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Params(Program.Fixture) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:249:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | f.Recipe.Parameters.Where(p=>p.Key is not null).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 18 | f.Recipe.Parameters.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.Where<Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Recipe.Parameters.Where(p=>p.Key is not null).ToDictionary(p=>p.Key,p=>p.Value,StringComparer.OrdinalIgnoreCase) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Recipe.Parameters.Where(p=>p.Key is not null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `WorkingRows` · L19–20

[tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:19–20](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L19-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> WorkingRows(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:249:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| initialize | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 20 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.NonPublic&#124;BindingFlags.Instance)!.Invoke(f.Backend,[s,values,initialize]) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.NonPublic&#124;BindingFlags.Instance) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Export` · L21–25

[tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:21–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs#L21-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource Source, string Path, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Bundle)> Export(bool) |
| 접근/수식자 | Private / async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource Source, string Path, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Bundle)> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs:249:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| init | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | ProtectedFixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 23 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 24 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | All | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 24 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 23 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true}]) |
| 23 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ProtectedFixture() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true}]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.004,-.005){IsDesignCoordinate=true} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"portable.a3offset.json") |
| 23 | local-declaration | 지역 변수를 선언합니다: var f=ProtectedFixture(); |
| 23 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 23 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"portable.a3offset.json"); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: f=ProtectedFixture() |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"portable.a3offset.json") |
| 24 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(s,init?All(s,0,0):s.Values,path,init,init,default) |
| 24 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,init?All(s,0,0):s.Values,path,init,init,default) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: All(s,0,0) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 24 | conditional-expression | 조건에 따라 결과식을 선택합니다: init?All(s,0,0):s.Values |
| 24 | local-declaration | 지역 변수를 선언합니다: var b=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 24 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,s,path,b); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: b=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/PortableOffsetCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
