# tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 5a88bef66f6d8859e1cb6a9864939459a33c395f575d8b10364d004d94dee80c |
| 파일 분류 | code |
| 원본 크기/행 | 12,418 bytes / 115 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/c568f9b60eb70c35a70c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 11–115 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunMeasurementStateChecks | MethodDeclaration | L13–114 | System.Threading.Tasks.Task Program.RunMeasurementStateChecks() |
| Working | LocalFunctionStatement | L15–16 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Working(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool) |
| Reset | LocalFunctionStatement | L17–18 | Drilling.UI.Menu.Menus.CManualInspectionSource Reset(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlySet<string>, System.Collections.Generic.IReadOnlyList<int>?) |
| Values | LocalFunctionStatement | L19–19 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Values(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlySet<string>) |
| ExportZero | LocalFunctionStatement | L20–24 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource S, string Path, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Bundle)> ExportZero(bool) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunMeasurementStateChecks` · L13–114

[tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:13–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L13-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunMeasurementStateChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 25 | Check | candidate | OverloadResolutionFailure |
| 27 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 27 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | System.IO.File.ReadAllTextAsync | candidate | OverloadResolutionFailure |
| 27 | (await f.Offsets.LoadLatest("QA")).Rows.Single | unresolved | None |
| 27 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | csv.Contains | unresolved | None |
| 28 | csv.Contains | unresolved | None |
| 29 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 29 | s.Values.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 33 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | (await f.Offsets.LoadLatest("QA")).Rows.Single | unresolved | None |
| 33 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 33 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | (await System.IO.File.ReadAllTextAsync(saved.FilePath)).Contains | unresolved | None |
| 35 | System.IO.File.ReadAllTextAsync | candidate | OverloadResolutionFailure |
| 37 | Check | candidate | OverloadResolutionFailure |
| 39 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 39 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | System.IO.File.ReadAllLinesAsync | candidate | OverloadResolutionFailure |
| 40 | Array.FindIndex | candidate | OverloadResolutionFailure |
| 40 | l.StartsWith | unresolved | None |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | string.IsNullOrWhiteSpace | candidate | OverloadResolutionFailure |
| 40 | string.Join | candidate | OverloadResolutionFailure |
| 40 | lines[i].Split(',').Take | unresolved | None |
| 40 | lines[i].Split | unresolved | None |
| 41 | System.IO.File.WriteAllLinesAsync | candidate | OverloadResolutionFailure |
| 41 | new CReviewOffsetFile(f.Root+"/Config").LoadLatest | candidate | OverloadResolutionFailure |
| 41 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | old.Rows.Single | unresolved | None |
| 41 | old.Rows.Single | unresolved | None |
| 43 | Check | candidate | OverloadResolutionFailure |
| 45 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 45 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | System.IO.File.ReadAllBytesAsync | candidate | OverloadResolutionFailure |
| 45 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 45 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | System.IO.File.ReadAllBytes(a.FilePath).SequenceEqual | candidate | OverloadResolutionFailure |
| 46 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 46 | b.Rows.Single | unresolved | None |
| 48 | Check | candidate | OverloadResolutionFailure |
| 50 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Reject | candidate | OverloadResolutionFailure |
| 50 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 50 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Check | candidate | OverloadResolutionFailure |
| 54 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 54 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | s.Points.Select(p=>p.OffsetKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 54 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 55 | Working | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Reset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Values | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 57 | Check | candidate | OverloadResolutionFailure |
| 59 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 59 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | s.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 59 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 59 | Working | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Reset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Values | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 62 | Check | candidate | OverloadResolutionFailure |
| 64 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | DateTimeOffset.Parse | resolved | System.DateTimeOffset System.DateTimeOffset.Parse(string) |
| 64 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 64 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | s.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 64 | s.Values.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 64 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 65 | s.Points.Select(p=>p.OffsetKey==other.OffsetKey?p with{IsMeasurementOffsetInitialized=false}:p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 65 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 66 | Working | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | True | candidate | OverloadResolutionFailure |
| 68 | Check | candidate | OverloadResolutionFailure |
| 70 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | DateTimeOffset.Parse | resolved | System.DateTimeOffset System.DateTimeOffset.Parse(string) |
| 70 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 70 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 70 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 70 | Working | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Reset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Values | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 73 | Check | candidate | OverloadResolutionFailure |
| 75 | ExportZero | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | b.SchemaVersion.EndsWith | resolved | bool string.EndsWith(string) |
| 75 | b.ReviewRows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 75 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 76 | True | candidate | OverloadResolutionFailure |
| 76 | f.Backend.ImportedInitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 78 | Check | candidate | OverloadResolutionFailure |
| 80 | ExportZero | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | s.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 81 | True | candidate | OverloadResolutionFailure |
| 81 | b.ReviewRows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 81 | f.Backend.ImportedInitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 83 | Check | candidate | OverloadResolutionFailure |
| 85 | ExportZero | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | JsonNode.Parse(CManualInspectionOffsetBundle.Serialize(b))!.AsObject | resolved | System.Text.Json.Nodes.JsonObject System.Text.Json.Nodes.JsonNode.AsObject() |
| 85 | JsonNode.Parse | resolved | System.Text.Json.Nodes.JsonNode? System.Text.Json.Nodes.JsonNode.Parse(string, System.Text.Json.Nodes.JsonNodeOptions?, System.Text.Json.JsonDocumentOptions) |
| 85 | CManualInspectionOffsetBundle.Serialize | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Serialize(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:102 |
| 86 | node["reviewRows"]!.AsArray | resolved | System.Text.Json.Nodes.JsonArray System.Text.Json.Nodes.JsonNode.AsArray() |
| 86 | row!.AsObject().Remove | resolved | bool System.Text.Json.Nodes.JsonObject.Remove(string) |
| 86 | row!.AsObject | resolved | System.Text.Json.Nodes.JsonObject System.Text.Json.Nodes.JsonNode.AsObject() |
| 86 | row.AsObject().Remove | resolved | bool System.Text.Json.Nodes.JsonObject.Remove(string) |
| 86 | row.AsObject | resolved | System.Text.Json.Nodes.JsonObject System.Text.Json.Nodes.JsonNode.AsObject() |
| 87 | node.ToJsonString | resolved | string System.Text.Json.Nodes.JsonNode.ToJsonString(System.Text.Json.JsonSerializerOptions?) |
| 87 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 87 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 87 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | True | candidate | OverloadResolutionFailure |
| 88 | old.ReviewRows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 90 | Check | candidate | OverloadResolutionFailure |
| 92 | ExportZero | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 92 | CManualInspectionOffsetBundle.Validate | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Validate(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:118 |
| 94 | Check | candidate | OverloadResolutionFailure |
| 96 | ExportZero | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 96 | s.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 96 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 96 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | b.ReviewRows.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 99 | Check | candidate | OverloadResolutionFailure |
| 103 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 103 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | System.IO.File.ReadAllLinesAsync | candidate | OverloadResolutionFailure |
| 103 | Array.FindIndex | candidate | OverloadResolutionFailure |
| 103 | l.StartsWith | unresolved | None |
| 103 | Array.IndexOf | candidate | OverloadResolutionFailure |
| 103 | lines[header].Split | unresolved | None |
| 103 | True | candidate | OverloadResolutionFailure |
| 104 | lines[header+1].Split | unresolved | None |
| 104 | string.Join | candidate | OverloadResolutionFailure |
| 104 | System.IO.File.WriteAllLinesAsync | candidate | OverloadResolutionFailure |
| 105 | new CReviewOffsetFile(f.Root+"/Config").LoadLatest | candidate | OverloadResolutionFailure |
| 105 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 105 | True | candidate | OverloadResolutionFailure |
| 108 | Check | candidate | OverloadResolutionFailure |
| 110 | ExportZero | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=false}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 110 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 110 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 111 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 111 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | bundle.ReviewRows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | await | 비동기 완료를 기다립니다: await Check("measurement_state_csv_preserves_explicit_init_zero_and_origin_time",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}] |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_csv_preserves_explicit_init_zero_and_origin_time",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=tr… |
| 27 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 27 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 27 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 27 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 27 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await f.Offsets.LoadLatest("QA")).Rows.Single() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 27 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 27 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]); |
| 27 | local-declaration | 지역 변수를 선언합니다: var csv=await System.IO.File.ReadAllTextAsync(saved.FilePath); |
| 27 | local-declaration | 지역 변수를 선언합니다: var row=(await f.Offsets.LoadLatest("QA")).Rows.Single(); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: csv=await System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: row=(await f.Offsets.LoadLatest("QA")).Rows.Single() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(csv.Contains("MEASUREMENT_STATE")&&csv.Contains("INITIALIZED")&&row.IsMeasurementOffsetInitialized&&row.MeasurementInitializedAt.HasValue) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Contains("MEASUREMENT_STATE") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: csv.Contains("INITIALIZED") |
| 29 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(s.Points.Single(p=>p.ShotNo==1).IsMeasurementOffsetInitialized&&s.Values.Values.All(v=>v.IsFinite)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.ShotNo==1) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Values.Values.All(v=>v.IsFinite) |
| 29 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 31 | await | 비동기 완료를 기다립니다: await Check("measurement_state_csv_keeps_real_measured_zero_distinct_from_init",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]);var row=(await f.Offsets.LoadLatest |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_csv_keeps_real_measured_zero_distinct_from_init",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]);var row=(await f.Offsets.LoadLa… |
| 33 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 33 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 33 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 33 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true} |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await f.Offsets.LoadLatest("QA")).Rows.Single() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 33 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 33 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]); |
| 33 | local-declaration | 지역 변수를 선언합니다: var row=(await f.Offsets.LoadLatest("QA")).Rows.Single(); |
| 33 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: row=(await f.Offsets.LoadLatest("QA")).Rows.Single() |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!row.IsMeasurementOffsetInitialized&&row.MeasurementInitializedAt is null&&!s.Points.Single(p=>p.ShotNo==1).IsMeasurementOffsetInitialized&&s.AppliedOffsetKeys.Count==1) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.ShotNo==1) |
| 35 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await System.IO.File.ReadAllTextAsync(saved.FilePath)).Contains("MEASURED")) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await System.IO.File.ReadAllTextAsync(saved.FilePath)).Contains("MEASURED") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 37 | await | 비동기 완료를 기다립니다: await Check("measurement_state_csv_legacy_header_without_optional_columns_still_loads_as_measured",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,-.002){IsDesignCoordinate=true}]);var lines |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_csv_legacy_header_without_optional_columns_still_loads_as_measured",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,-.002){IsDesignCoordinate=true}]);var l… |
| 39 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 39 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.001,-.002){IsDesignCoordinate=true}]) |
| 39 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllLinesAsync(saved.FilePath) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.001,-.002){IsDesignCoordinate=true}]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,-.002){IsDesignCoordinate=true} |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllLinesAsync(saved.FilePath) |
| 39 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 39 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,-.002){IsDesignCoordinate=true}]); |
| 39 | local-declaration | 지역 변수를 선언합니다: var lines=await System.IO.File.ReadAllLinesAsync(saved.FilePath); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.001,-.002){IsDesignCoordinate=true}]) |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: lines=await System.IO.File.ReadAllLinesAsync(saved.FilePath) |
| 40 | assignment | 값을 대상에 대입합니다: lines[i]=string.Join(',',lines[i].Split(',').Take(5)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.FindIndex(lines,l=>l.StartsWith("CELLID,",StringComparison.Ordinal)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: l.StartsWith("CELLID,",StringComparison.Ordinal) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(header>=0) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(lines[i]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(',',lines[i].Split(',').Take(5)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines[i].Split(',').Take(5) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines[i].Split(',') |
| 40 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=header; i<lines.Length; i++) |
| 40 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(lines[i])) |
| 40 | local-declaration | 지역 변수를 선언합니다: var header=Array.FindIndex(lines,l=>l.StartsWith("CELLID,",StringComparison.Ordinal)); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: header=Array.FindIndex(lines,l=>l.StartsWith("CELLID,",StringComparison.Ordinal)) |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: i=header |
| 41 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllLinesAsync(saved.FilePath,lines) |
| 41 | await | 비동기 완료를 기다립니다: await new CReviewOffsetFile(f.Root+"/Config").LoadLatest("QA") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllLinesAsync(saved.FilePath,lines) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(f.Root+"/Config").LoadLatest("QA") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(f.Root+"/Config") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(old.Rows.Single().ReviewOffsetX==.001&&!old.Rows.Single().IsMeasurementOffsetInitialized&&!old.HasMeasurementStateMetadata) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Rows.Single() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.Rows.Single() |
| 41 | local-declaration | 지역 변수를 선언합니다: var old=await new CReviewOffsetFile(f.Root+"/Config").LoadLatest("QA"); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: old=await new CReviewOffsetFile(f.Root+"/Config").LoadLatest("QA") |
| 43 | await | 비동기 완료를 기다립니다: await Check("measurement_state_csv_state_only_transition_creates_new_file_and_preserves_old_bytes",async()=> { var f=new Fixture();var a=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]);var bytes=await Syst |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_csv_state_only_transition_creates_new_file_and_preserves_old_bytes",async()=> { var f=new Fixture();var a=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]);var bytes=await … |
| 45 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 45 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 45 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 45 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 45 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllBytesAsync(a.FilePath) |
| 45 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true} |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytesAsync(a.FilePath) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 45 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 45 | local-declaration | 지역 변수를 선언합니다: var a=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]); |
| 45 | local-declaration | 지역 변수를 선언합니다: var bytes=await System.IO.File.ReadAllBytesAsync(a.FilePath); |
| 45 | local-declaration | 지역 변수를 선언합니다: var b=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: a=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true}]) |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: bytes=await System.IO.File.ReadAllBytesAsync(a.FilePath) |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: b=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.FilePath!=b.FilePath&&System.IO.File.ReadAllBytes(a.FilePath).SequenceEqual(bytes)&&b.Rows.Single().IsMeasurementOffsetInitialized) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(a.FilePath).SequenceEqual(bytes) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(a.FilePath) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.Rows.Single() |
| 48 | await | 비동기 완료를 기다립니다: await Check("measurement_state_csv_rejects_initialized_nonzero_instead_of_hiding_real_offset",async()=> { var f=new Fixture();await Reject(()=>f.Offsets.SaveNew("QA",[new(1,"A1",.001,0){IsDesignCoordinate=true,IsMeasurementOffsetI |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_csv_rejects_initialized_nonzero_instead_of_hiding_real_offset",async()=> { var f=new Fixture();await Reject(()=>f.Offsets.SaveNew("QA",[new(1,"A1",.001,0){IsDesignCoordinate=true,IsMeasurementOff… |
| 50 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 50 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 50 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Offsets.SaveNew("QA",[new(1,"A1",.001,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}])) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Offsets.SaveNew("QA",[new(1,"A1",.001,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}])) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.001,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.001,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 50 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 52 | await | 비동기 완료를 기다립니다: await Check("measurement_state_scoped_cell_init_resets_hidden_same_cell_legacy_but_preserves_other_cells",async()=> { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ999", |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_scoped_cell_init_resets_hidden_same_cell_legacy_but_preserves_other_cells",async()=> { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ9… |
| 54 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 54 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 54 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 54 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ999",.7,.8){IsDesignCoordinate=true},new(99,"ZZ999",.9,1){IsDesignCoordinate=true}]) |
| 54 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ999",.7,.8){IsDesignCoordinate=true},new(99,"ZZ999",.9,1){IsDesignCoordinate=true}]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.004,-.005){IsDesignCoordinate=true} |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"ZZ999",.7,.8){IsDesignCoordinate=true} |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"ZZ999",.9,1){IsDesignCoordinate=true} |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey).ToHashSet() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey) |
| 54 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 54 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 54 | local-declaration | 지역 변수를 선언합니다: var keys=s.Points.Select(p=>p.OffsetKey).ToHashSet(); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: keys=s.Points.Select(p=>p.OffsetKey).ToHashSet() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Working(f,Reset(s,keys,[1]),Values(s,keys)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reset(s,keys,[1]) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Values(s,keys) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next["1:ZZ999"].ReviewOffsetX==0&&next["1:ZZ999"].IsMeasurementOffsetInitialized&&next["99:ZZ999"].ReviewOffsetX==.9&&!next["99:ZZ999"].IsMeasurementOffsetInitialized) |
| 55 | local-declaration | 지역 변수를 선언합니다: var next=Working(f,Reset(s,keys,[1]),Values(s,keys)); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: next=Working(f,Reset(s,keys,[1]),Values(s,keys)) |
| 57 | await | 비동기 완료를 기다립니다: await Check("measurement_state_scoped_head_init_keeps_unknown_head_legacy_rows",async()=> { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ999",.7,.8){IsDesignCoordinate= |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_scoped_head_init_keeps_unknown_head_legacy_rows",async()=> { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ999",.7,.8){IsDesignCoordin… |
| 59 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 59 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 59 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ999",.7,.8){IsDesignCoordinate=true}]) |
| 59 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.004,-.005){IsDesignCoordinate=true},new(1,"ZZ999",.7,.8){IsDesignCoordinate=true}]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.004,-.005){IsDesignCoordinate=true} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"ZZ999",.7,.8){IsDesignCoordinate=true} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.First(p=>p.ShotNo==1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{target.OffsetKey} |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Working(f,Reset(s,keys),Values(s,keys)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reset(s,keys) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Values(s,keys) |
| 59 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 59 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 59 | local-declaration | 지역 변수를 선언합니다: var target=s.Points.First(p=>p.ShotNo==1); |
| 59 | local-declaration | 지역 변수를 선언합니다: var keys=new HashSet<string>{target.OffsetKey}; |
| 59 | local-declaration | 지역 변수를 선언합니다: var next=Working(f,Reset(s,keys),Values(s,keys)); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: target=s.Points.First(p=>p.ShotNo==1) |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: keys=new HashSet<string>{target.OffsetKey} |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: next=Working(f,Reset(s,keys),Values(s,keys)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next["1:A1"].IsMeasurementOffsetInitialized&&next["1:A1"].ReviewOffsetX==0&&next["1:ZZ999"].ReviewOffsetX==.7&&!next["1:ZZ999"].IsMeasurementOffsetInitialized) |
| 62 | await | 비동기 완료를 기다립니다: await Check("measurement_state_unrelated_partial_save_does_not_renew_old_init_timestamp",async()=> { var f=new Fixture();var oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00");await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){I |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_unrelated_partial_save_does_not_renew_old_init_timestamp",async()=> { var f=new Fixture();var oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00");await f.Offsets.SaveNew("QA",[new(1,"A1",0,… |
| 64 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 64 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 64 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=oldTime |
| 64 | assignment | 값을 대상에 대입합니다: values[other.Key]=new(1,2) |
| 64 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=oldTime}]) |
| 64 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Parse("2026-11-01T03:00:00+09:00") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=oldTime}]) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=oldTime} |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.First(p=>p.ShotNo!=1) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Values.ToDictionary(p=>p.Key,p=>p.Value) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,2) |
| 64 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 64 | local-declaration | 지역 변수를 선언합니다: var oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00"); |
| 64 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 64 | local-declaration | 지역 변수를 선언합니다: var other=s.Points.First(p=>p.ShotNo!=1); |
| 64 | local-declaration | 지역 변수를 선언합니다: var values=s.Values.ToDictionary(p=>p.Key,p=>p.Value); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00") |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: other=s.Points.First(p=>p.ShotNo!=1) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: values=s.Values.ToDictionary(p=>p.Key,p=>p.Value) |
| 65 | assignment | 값을 대상에 대입합니다: Points=s.Points.Select(p=>p.OffsetKey==other.OffsetKey?p with{IsMeasurementOffsetInitialized=false}:p).ToArray() |
| 65 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 65 | assignment | 값을 대상에 대입합니다: HasExplicitMeasurementState=true |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey==other.OffsetKey?p with{IsMeasurementOffsetInitialized=false}:p).ToArray() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p.OffsetKey==other.OffsetKey?p with{IsMeasurementOffsetInitialized=false}:p) |
| 65 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.OffsetKey==other.OffsetKey?p with{IsMeasurementOffsetInitialized=false}:p |
| 65 | local-declaration | 지역 변수를 선언합니다: var measured=s with{Points=s.Points.Select(p=>p.OffsetKey==other.OffsetKey?p with{IsMeasurementOffsetInitialized=false}:p).ToArray(),HasExplicitMeasurementState=true}; |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: measured=s with{Points=s.Points.Select(p=>p.OffsetKey==other.OffsetKey?p with{IsMeasurementOffsetInitialized=false}:p).ToArray(),HasExplicitMeasurementState=true} |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Working(f,measured,values) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next["1:A1"].IsMeasurementOffsetInitialized&&next["1:A1"].MeasurementInitializedAt==oldTime) |
| 66 | local-declaration | 지역 변수를 선언합니다: var next=Working(f,measured,values); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: next=Working(f,measured,values) |
| 68 | await | 비동기 완료를 기다립니다: await Check("measurement_state_reinit_same_zero_explicitly_renews_only_its_scope_timestamp",async()=> { var f=new Fixture();var oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00");await f.Offsets.SaveNew("QA",[new(1,"A1",0,0 |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_reinit_same_zero_explicitly_renews_only_its_scope_timestamp",async()=> { var f=new Fixture();var oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00");await f.Offsets.SaveNew("QA",[new(1,"A1"… |
| 70 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 70 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 70 | assignment | 값을 대상에 대입합니다: MeasurementInitializedAt=oldTime |
| 70 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=oldTime}]) |
| 70 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Parse("2026-11-01T03:00:00+09:00") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=oldTime}]) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true,MeasurementInitializedAt=oldTime} |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.ShotNo==1) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string>{target.OffsetKey} |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Working(f,Reset(s,keys),Values(s,keys)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reset(s,keys) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Values(s,keys) |
| 70 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 70 | local-declaration | 지역 변수를 선언합니다: var oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00"); |
| 70 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 70 | local-declaration | 지역 변수를 선언합니다: var target=s.Points.Single(p=>p.ShotNo==1); |
| 70 | local-declaration | 지역 변수를 선언합니다: var keys=new HashSet<string>{target.OffsetKey}; |
| 70 | local-declaration | 지역 변수를 선언합니다: var next=Working(f,Reset(s,keys),Values(s,keys)); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: oldTime=DateTimeOffset.Parse("2026-11-01T03:00:00+09:00") |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: target=s.Points.Single(p=>p.ShotNo==1) |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: keys=new HashSet<string>{target.OffsetKey} |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: next=Working(f,Reset(s,keys),Values(s,keys)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next["1:A1"].IsMeasurementOffsetInitialized&&next["1:A1"].MeasurementInitializedAt is null) |
| 73 | await | 비동기 완료를 기다립니다: await Check("measurement_state_portable_schema_two_preserves_init_and_import_metadata",async()=> { var(f,s,path,b)=await ExportZero(true);True(b.SchemaVersion.EndsWith("/2")&&b.ReviewRows.Single(r=>r.ShotId=="A1").IsMeasurementOff |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_portable_schema_two_preserves_init_and_import_metadata",async()=> { var(f,s,path,b)=await ExportZero(true);True(b.SchemaVersion.EndsWith("/2")&&b.ReviewRows.Single(r=>r.ShotId=="A1").IsMeasuremen… |
| 75 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await ExportZero(true) |
| 75 | await | 비동기 완료를 기다립니다: await ExportZero(true) |
| 75 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportZero(true) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.SchemaVersion.EndsWith("/2")&&b.ReviewRows.Single(r=>r.ShotId=="A1").IsMeasurementOffsetInitialized) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.SchemaVersion.EndsWith("/2") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Single(r=>r.ShotId=="A1") |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 75 | local-declaration | 지역 변수를 선언합니다: var imported=await f.Backend.ImportOffsetBundleAsync(s,path,default); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: imported=await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.ShotNo==1) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(imported[target.Key]==ST_MANUAL_OFFSET.Zero&&f.Backend.ImportedInitializedOffsetKeys.Contains(target.OffsetKey)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedInitializedOffsetKeys.Contains(target.OffsetKey) |
| 76 | local-declaration | 지역 변수를 선언합니다: var target=s.Points.Single(p=>p.ShotNo==1); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: target=s.Points.Single(p=>p.ShotNo==1) |
| 78 | await | 비동기 완료를 기다립니다: await Check("measurement_state_portable_measured_zero_has_no_initialized_import_metadata",async()=> { var(f,s,path,b)=await ExportZero(false);await f.Backend.ImportOffsetBundleAsync(s,path,default);var real=s.Points.Single(p=>p.Sh |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_portable_measured_zero_has_no_initialized_import_metadata",async()=> { var(f,s,path,b)=await ExportZero(false);await f.Backend.ImportOffsetBundleAsync(s,path,default);var real=s.Points.Single(p=>… |
| 80 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await ExportZero(false) |
| 80 | await | 비동기 완료를 기다립니다: await ExportZero(false) |
| 80 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportZero(false) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Single(p=>p.ShotNo==1) |
| 80 | local-declaration | 지역 변수를 선언합니다: var real=s.Points.Single(p=>p.ShotNo==1); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: real=s.Points.Single(p=>p.ShotNo==1) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!b.ReviewRows.Single(r=>r.ShotId=="A1").IsMeasurementOffsetInitialized&&!f.Backend.ImportedInitializedOffsetKeys.Contains(real.OffsetKey)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.Single(r=>r.ShotId=="A1") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedInitializedOffsetKeys.Contains(real.OffsetKey) |
| 83 | await | 비동기 완료를 기다립니다: await Check("measurement_state_portable_schema_one_without_new_fields_remains_supported",async()=> { var(f,s,path,b)=await ExportZero(false);var node=JsonNode.Parse(CManualInspectionOffsetBundle.Serialize(b))!.AsObject();node["sch |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_portable_schema_one_without_new_fields_remains_supported",async()=> { var(f,s,path,b)=await ExportZero(false);var node=JsonNode.Parse(CManualInspectionOffsetBundle.Serialize(b))!.AsObject();node[… |
| 85 | assignment | 값을 대상에 대입합니다: var(f,s,path,b)=await ExportZero(false) |
| 85 | assignment | 값을 대상에 대입합니다: node["schemaVersion"]=CManualInspectionOffsetBundle.LegacySchema |
| 85 | await | 비동기 완료를 기다립니다: await ExportZero(false) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportZero(false) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonNode.Parse(CManualInspectionOffsetBundle.Serialize(b))!.AsObject() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonNode.Parse(CManualInspectionOffsetBundle.Serialize(b)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Serialize(b) |
| 85 | local-declaration | 지역 변수를 선언합니다: var node=JsonNode.Parse(CManualInspectionOffsetBundle.Serialize(b))!.AsObject(); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: node=JsonNode.Parse(CManualInspectionOffsetBundle.Serialize(b))!.AsObject() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: node["reviewRows"]!.AsArray() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row!.AsObject().Remove("isMeasurementOffsetInitialized") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row!.AsObject() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.AsObject().Remove("measurementInitializedAt") |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.AsObject() |
| 86 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in node["reviewRows"]!.AsArray()) |
| 87 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,json) |
| 87 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: node.ToJsonString() |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,json) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(json) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 87 | local-declaration | 지역 변수를 선언합니다: var json=node.ToJsonString(); |
| 87 | local-declaration | 지역 변수를 선언합니다: var old=CManualInspectionOffsetBundle.Deserialize(json); |
| 87 | local-declaration | 지역 변수를 선언합니다: var imported=await f.Backend.ImportOffsetBundleAsync(s,path,default); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: json=node.ToJsonString() |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: old=CManualInspectionOffsetBundle.Deserialize(json) |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: imported=await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(old.SchemaVersion==CManualInspectionOffsetBundle.LegacySchema&&old.ReviewRows.All(r=>!r.IsMeasurementOffsetInitialized)&&imported.Count==s.Points.Count) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: old.ReviewRows.All(r=>!r.IsMeasurementOffsetInitialized) |
| 90 | await | 비동기 완료를 기다립니다: await Check("measurement_state_portable_schema_one_cannot_inject_new_init_state",async()=> { var(_,_,_,b)=await ExportZero(true);await Reject(()=>Task.Run(()=>CManualInspectionOffsetBundle.Validate(b with{SchemaVersion=CManualInsp |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_portable_schema_one_cannot_inject_new_init_state",async()=> { var(_,_,_,b)=await ExportZero(true);await Reject(()=>Task.Run(()=>CManualInspectionOffsetBundle.Validate(b with{SchemaVersion=CManual… |
| 92 | assignment | 값을 대상에 대입합니다: var(_,_,_,b)=await ExportZero(true) |
| 92 | assignment | 값을 대상에 대입합니다: SchemaVersion=CManualInspectionOffsetBundle.LegacySchema |
| 92 | await | 비동기 완료를 기다립니다: await ExportZero(true) |
| 92 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>CManualInspectionOffsetBundle.Validate(b with{SchemaVersion=CManualInspectionOffsetBundle.LegacySchema}))) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportZero(true) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>CManualInspectionOffsetBundle.Validate(b with{SchemaVersion=CManualInspectionOffsetBundle.LegacySchema}))) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>CManualInspectionOffsetBundle.Validate(b with{SchemaVersion=CManualInspectionOffsetBundle.LegacySchema})) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Validate(b with{SchemaVersion=CManualInspectionOffsetBundle.LegacySchema}) |
| 94 | await | 비동기 완료를 기다립니다: await Check("measurement_state_portable_full_init_export_carries_gray_metadata_for_known_and_legacy_rows",async()=> { var(f,s,_,_)=await ExportZero(false);var path=Path.Combine(f.Root,"all-init.json");var zero=s.Points.ToDictionar |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_portable_full_init_export_carries_gray_metadata_for_known_and_legacy_rows",async()=> { var(f,s,_,_)=await ExportZero(false);var path=Path.Combine(f.Root,"all-init.json");var zero=s.Points.ToDicti… |
| 96 | assignment | 값을 대상에 대입합니다: var(f,s,_,_)=await ExportZero(false) |
| 96 | await | 비동기 완료를 기다립니다: await ExportZero(false) |
| 96 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(s,zero,path,true,true,default) |
| 96 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportZero(false) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"all-init.json") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,zero,path,true,true,default) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 96 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"all-init.json"); |
| 96 | local-declaration | 지역 변수를 선언합니다: var zero=s.Points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero); |
| 96 | local-declaration | 지역 변수를 선언합니다: var b=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"all-init.json") |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: zero=s.Points.ToDictionary(p=>p.Key,_=>ST_MANUAL_OFFSET.Zero) |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: b=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(b.InitializeAllReviewRows&&b.ReviewRows.All(r=>r.IsMeasurementOffsetInitialized&&r.XMm==0&&r.YMm==0)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.ReviewRows.All(r=>r.IsMeasurementOffsetInitialized&&r.XMm==0&&r.YMm==0) |
| 99 | await | 비동기 완료를 기다립니다: await Check("measurement_state_csv_invalid_state_and_timestamp_are_not_silently_treated_as_measured",async()=> { foreach(var column in new[]{"MEASUREMENT_STATE","MEASUREMENT_INITIALIZED_AT"}) { var f=new Fixture();var saved=await  |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_csv_invalid_state_and_timestamp_are_not_silently_treated_as_measured",async()=> { foreach(var column in new[]{"MEASUREMENT_STATE","MEASUREMENT_INITIALIZED_AT"}) { var f=new Fixture();var saved=aw… |
| 101 | foreach | 컬렉션 요소를 순회합니다: foreach (var column in new[]{"MEASUREMENT_STATE","MEASUREMENT_INITIALIZED_AT"}) |
| 103 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 103 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 103 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 103 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllLinesAsync(saved.FilePath) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllLinesAsync(saved.FilePath) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.FindIndex(lines,l=>l.StartsWith("CELLID,",StringComparison.Ordinal)) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: l.StartsWith("CELLID,",StringComparison.Ordinal) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.IndexOf(lines[header].Split(','),column) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines[header].Split(',') |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(index>=0) |
| 103 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 103 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]); |
| 103 | local-declaration | 지역 변수를 선언합니다: var lines=await System.IO.File.ReadAllLinesAsync(saved.FilePath); |
| 103 | local-declaration | 지역 변수를 선언합니다: var header=Array.FindIndex(lines,l=>l.StartsWith("CELLID,",StringComparison.Ordinal)); |
| 103 | local-declaration | 지역 변수를 선언합니다: var index=Array.IndexOf(lines[header].Split(','),column); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: lines=await System.IO.File.ReadAllLinesAsync(saved.FilePath) |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: header=Array.FindIndex(lines,l=>l.StartsWith("CELLID,",StringComparison.Ordinal)) |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: index=Array.IndexOf(lines[header].Split(','),column) |
| 104 | assignment | 값을 대상에 대입합니다: row[index]="INVALID_STATE_OR_TIMESTAMP" |
| 104 | assignment | 값을 대상에 대입합니다: lines[header+1]=string.Join(',',row) |
| 104 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllLinesAsync(saved.FilePath,lines) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lines[header+1].Split(',') |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(',',row) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllLinesAsync(saved.FilePath,lines) |
| 104 | local-declaration | 지역 변수를 선언합니다: var row=lines[header+1].Split(','); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: row=lines[header+1].Split(',') |
| 105 | assignment | 값을 대상에 대입합니다: rejected=true |
| 105 | assignment | 값을 대상에 대입합니다: rejected=true |
| 105 | assignment | 값을 대상에 대입합니다: rejected=true |
| 105 | await | 비동기 완료를 기다립니다: await new CReviewOffsetFile(f.Root+"/Config").LoadLatest("QA") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(f.Root+"/Config").LoadLatest("QA") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(f.Root+"/Config") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rejected) |
| 105 | catch | 지정 예외를 처리합니다: catch (CReviewOffsetValidationException) |
| 105 | catch | 지정 예외를 처리합니다: catch (InvalidDataException) |
| 105 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 105 | local-declaration | 지역 변수를 선언합니다: var rejected=false; |
| 105 | try | 예외 처리 범위입니다: try |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: rejected=false |
| 108 | await | 비동기 완료를 기다립니다: await Check("measurement_state_active_export_keeps_saved_init_even_after_unsaved_new_measurement",async()=> { var(f,s,_,_)=await ExportZero(true);var fresh=s with{Points=s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=fal |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_state_active_export_keeps_saved_init_even_after_unsaved_new_measurement",async()=> { var(f,s,_,_)=await ExportZero(true);var fresh=s with{Points=s.Points.Select(p=>p with{IsMeasurementOffsetInitialized… |
| 110 | assignment | 값을 대상에 대입합니다: var(f,s,_,_)=await ExportZero(true) |
| 110 | assignment | 값을 대상에 대입합니다: Points=s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=false}).ToArray() |
| 110 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=false |
| 110 | await | 비동기 완료를 기다립니다: await ExportZero(true) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportZero(true) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=false}).ToArray() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=false}) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"active-after-unsaved-measurement.json") |
| 110 | local-declaration | 지역 변수를 선언합니다: var fresh=s with{Points=s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=false}).ToArray()}; |
| 110 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"active-after-unsaved-measurement.json"); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: fresh=s with{Points=s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=false}).ToArray()} |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"active-after-unsaved-measurement.json") |
| 111 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(fresh,fresh.Values,path,false,false,default) |
| 111 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(fresh,fresh.Values,path,false,false,default) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 111 | local-declaration | 지역 변수를 선언합니다: var bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(bundle.ReviewRows.Single(r=>r.ShotId=="A1").IsMeasurementOffsetInitialized&&!bundle.IsDraft) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.ReviewRows.Single(r=>r.ShotId=="A1") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunMeasurementStateChecks"]
 N0["L40 for"]
 M -->|포함| N0
 N1["L40 if"]
 M -->|포함| N1
 N2["L86 foreach"]
 M -->|포함| N2
 N3["L101 foreach"]
 M -->|포함| N3
 N4["L105 catch"]
 N3 -->|포함| N4
 N5["L105 catch"]
 N3 -->|포함| N5
 N6["L105 catch"]
 N3 -->|포함| N6
 N7["L105 try"]
 N3 -->|포함| N7
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Working` · L15–16

[tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:15–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L15-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Working(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| resetAll | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 16 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.Instance&#124;BindingFlags.NonPublic)!.Invoke(f.Backend,[s,values,resetAll]) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("BuildWorkingRows",BindingFlags.Instance&#124;BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Reset` · L17–18

[tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:17–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L17-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource Reset(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlySet<string>, System.Collections.Generic.IReadOnlyList<int>?) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlySet<string> | None | False /  |
| cells | System.Collections.Generic.IReadOnlyList<int>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized&#124;&#124;keys.Contains(p.OffsetKey)}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 18 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 18 | keys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | assignment | 값을 대상에 대입합니다: Points=s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized&#124;&#124;keys.Contains(p.OffsetKey)}).ToArray() |
| 18 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized&#124;&#124;keys.Contains(p.OffsetKey) |
| 18 | assignment | 값을 대상에 대입합니다: InitializationOffsetKeys=keys |
| 18 | assignment | 값을 대상에 대입합니다: InitializationCellNos=cells??[] |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized&#124;&#124;keys.Contains(p.OffsetKey)}).ToArray() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p=>p with{IsMeasurementOffsetInitialized=p.IsMeasurementOffsetInitialized&#124;&#124;keys.Contains(p.OffsetKey)}) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(p.OffsetKey) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Values` · L19–19

[tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Values(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlySet<string>) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| s | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlySet<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | s.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 19 | keys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.ToDictionary(p=>p.Key,p=>keys.Contains(p.OffsetKey)?ST_MANUAL_OFFSET.Zero:s.Values[p.Key]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(p.OffsetKey) |
| 19 | conditional-expression | 조건에 따라 결과식을 선택합니다: keys.Contains(p.OffsetKey)?ST_MANUAL_OFFSET.Zero:s.Values[p.Key] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExportZero` · L20–24

[tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:20–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs#L20-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource S, string Path, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Bundle)> ExportZero(bool) |
| 접근/수식자 | Private / async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource S, string Path, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Bundle)> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| init | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 22 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 23 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 23 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 22 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=init |
| 22 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=init}]) |
| 22 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=init}]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=init} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"state.json") |
| 22 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 22 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 22 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"state.json"); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"state.json") |
| 23 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 23 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,s,path,CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path))); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/MeasurementStateCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
