# tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | eab594197a562615b34ed61d87a795199ff9e6c76f69d1fbe6c675d4df177cc1 |
| 파일 분류 | code |
| 원본 크기/행 | 12,113 bytes / 123 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/3efb71703ae5b8185939.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 9–123 | Program |
| ExtraResultRoots | ClassDeclaration | 116–122 | ExtraResultRoots:CReviewResultFileBase |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunFinalOffsetSnapshotChecks | MethodDeclaration | L11–114 | System.Threading.Tasks.Task Program.RunFinalOffsetSnapshotChecks() |
| RootPath | PropertyDeclaration | L118–118 | string Program.ExtraResultRoots.RootPath |
| SearchRootPaths | PropertyDeclaration | L119–119 | System.Collections.Generic.IReadOnlyList<string> Program.ExtraResultRoots.SearchRootPaths |
| Load | MethodDeclaration | L120–120 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Program.ExtraResultRoots.Load(string, System.Threading.CancellationToken) |
| Save | MethodDeclaration | L121–121 | System.Threading.Tasks.Task Program.ExtraResultRoots.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunFinalOffsetSnapshotChecks` · L11–114

[tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:11–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs#L11-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunFinalOffsetSnapshotChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:214:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Check | candidate | OverloadResolutionFailure |
| 15 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 17 | True | candidate | OverloadResolutionFailure |
| 17 | final.ValuesByPointKey.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 18 | final.InitializedOffsetKeys.SetEquals | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 18 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 20 | Check | candidate | OverloadResolutionFailure |
| 22 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 22 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 23 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 23 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 23 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 25 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 26 | True | candidate | OverloadResolutionFailure |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 27 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 27 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 27 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 29 | Check | candidate | OverloadResolutionFailure |
| 31 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 31 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | names.Select(name=>typeof(CManualInspectionBackend).GetField(name,BindingFlags.Instance&#124;BindingFlags.NonPublic)!).ToArray | resolved | System.Reflection.FieldInfo[] System.Collections.Generic.IEnumerable<System.Reflection.FieldInfo>.ToArray<System.Reflection.FieldInfo>() |
| 33 | names.Select | resolved | System.Collections.Generic.IEnumerable<System.Reflection.FieldInfo> System.Collections.Generic.IEnumerable<string>.Select<string, System.Reflection.FieldInfo>(System.Func<string, System.Reflection.FieldInfo>) |
| 33 | typeof(CManualInspectionBackend).GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 34 | fields.Select(field=>field.GetValue(f.Backend)).ToArray | resolved | object?[] System.Collections.Generic.IEnumerable<object?>.ToArray<object?>() |
| 34 | fields.Select | resolved | System.Collections.Generic.IEnumerable<object?> System.Collections.Generic.IEnumerable<System.Reflection.FieldInfo>.Select<System.Reflection.FieldInfo, object?>(System.Func<System.Reflection.FieldInfo, object?>) |
| 34 | field.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 35 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 35 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | fields.Select((field,index)=>ReferenceEquals(before[index],field.GetValue(f.Backend))).All | resolved | bool System.Collections.Generic.IEnumerable<bool>.All<bool>(System.Func<bool, bool>) |
| 36 | fields.Select | resolved | System.Collections.Generic.IEnumerable<bool> System.Collections.Generic.IEnumerable<System.Reflection.FieldInfo>.Select<System.Reflection.FieldInfo, bool>(System.Func<System.Reflection.FieldInfo, int, bool>) |
| 36 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 36 | field.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 37 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | f.Backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Check | candidate | OverloadResolutionFailure |
| 41 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 41 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 43 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | final.AppliedPointKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 44 | final.InitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 45 | final.InitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 45 | final.ValuesByPointKey.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 46 | True | candidate | OverloadResolutionFailure |
| 48 | Check | candidate | OverloadResolutionFailure |
| 50 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 51 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 51 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | source.Points.Take(1).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 52 | source.Points.Take | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Take<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(int) |
| 52 | source.Values.Take(1).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 52 | source.Values.Take | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Take<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(int) |
| 53 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 53 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 54 | f.Backend.ExportFinalOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 54 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | source.Points.Select(point=>point.OffsetKey).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 55 | source.Points.Select(point=>point.OffsetKey).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>() |
| 55 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | bundle.ReviewRows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 57 | bundle.ReviewRows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_ROW, bool>) |
| 59 | True | candidate | OverloadResolutionFailure |
| 59 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 61 | Check | candidate | OverloadResolutionFailure |
| 63 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 63 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 64 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 65 | f.Backend.ExportFinalOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | CManualInspectionOffsetBundle.Deserialize | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE Drilling.Common.Review.ManualInspection.CManualInspectionOffsetBundle.Deserialize(string) · Drilling.Common/Review/ManualInspection/CManualInspectionOffsetBundle.cs:108 |
| 65 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 66 | True | candidate | OverloadResolutionFailure |
| 66 | bundle.RetainedHistoricalRows.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET_BUNDLE_HISTORY_ROW, bool>) |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 67 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 69 | Check | candidate | OverloadResolutionFailure |
| 71 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 71 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | System.IO.File.GetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 72 | System.IO.File.ReadAllTextAsync | candidate | OverloadResolutionFailure |
| 73 | System.IO.File.WriteAllTextAsync | candidate | OverloadResolutionFailure |
| 73 | text.Replace | unresolved | None |
| 73 | System.IO.File.SetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 74 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 77 | Check | candidate | OverloadResolutionFailure |
| 79 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | source.Points.Select((point,index)=>index==0?point with { XMm=point.XMm+1 }:point).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 82 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 83 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 84 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | f.Backend.ExportFinalOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | True | candidate | OverloadResolutionFailure |
| 84 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 86 | Check | candidate | OverloadResolutionFailure |
| 88 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | new CManualInspectionBackend | candidate | NotCreatable |
| 89 | new | unresolved | None |
| 89 | new RecipesFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | new Exception | resolved | System.Exception.Exception(string?) |
| 90 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Text.Json.JsonSerializerOptions?) |
| 90 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_SYSTEM_PARAMETER[]>(Drilling.Common.Managers.ST_SYSTEM_PARAMETER[], System.Text.Json.JsonSerializerOptions?) |
| 90 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 91 | backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | backend.ExportFinalOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | True | candidate | OverloadResolutionFailure |
| 92 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Text.Json.JsonSerializerOptions?) |
| 92 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<Drilling.Common.Managers.ST_SYSTEM_PARAMETER[]>(Drilling.Common.Managers.ST_SYSTEM_PARAMETER[], System.Text.Json.JsonSerializerOptions?) |
| 92 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 94 | Check | candidate | OverloadResolutionFailure |
| 96 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | new ExtraResultRoots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | new CManualInspectionBackend | candidate | NotCreatable |
| 96 | new | unresolved | None |
| 96 | new RecipesFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | results.SearchRootPaths.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 97 | backend.WatchRoots.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string, System.Collections.Generic.IEqualityComparer<string>?) |
| 97 | backend.WatchRoots.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string, System.Collections.Generic.IEqualityComparer<string>?) |
| 99 | Check | candidate | OverloadResolutionFailure |
| 101 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 102 | f.Review.CreateAllPlan(f.Recipe,11).Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 102 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 104 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 104 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 105 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 106 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | f.Backend.ExportFinalOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | True | candidate | OverloadResolutionFailure |
| 107 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 107 | System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 107 | System.IO.File.ReadAllBytes | candidate | OverloadResolutionFailure |
| 108 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 108 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | f.Backend.ReadSavedOffsetSnapshotAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 110 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 111 | True | candidate | OverloadResolutionFailure |
| 111 | source.Points.Select(point=>point.OffsetKey).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 111 | source.Points.Select(point=>point.OffsetKey).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>() |
| 111 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 112 | f.Backend.ExportFinalOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | await | 비동기 완료를 기다립니다: await Check("final_native_empty_model_is_no_file_and_no_measured_zero",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))!; T |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_empty_model_is_no_file_and_no_measured_zero",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))… |
| 15 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 15 | await | 비동기 완료를 기다립니다: await f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 15 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 15 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 15 | local-declaration | 지역 변수를 선언합니다: var final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))!; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))! |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.FilePath==""&&final.FileName==""&&final.SavedAt is null&&final.RowCount==0&&final.AppliedPointKeys.Count==0) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.ValuesByPointKey.Values.All(value=>value==ST_MANUAL_OFFSET.Zero) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.ValuesByPointKey.Count==source.Points.Count&&final.ValuesByPointKey.Values.All(value=>value==ST_MANUAL_OFFSET.Zero) &&final.InitializedOffsetKeys.SetEquals(source.Points.Select(point=>point.OffsetKey))) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.InitializedOffsetKeys.SetEquals(source.Points.Select(point=>point.OffsetKey)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.OffsetKey) |
| 20 | await | 비동기 완료를 기다립니다: await Check("final_native_saved_map_has_actual_byte_identity_and_ignores_old_raw",async()=> { var f=new Fixture();var old=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]);var source=await f.Backend.Lo |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_saved_map_has_actual_byte_identity_and_ignores_old_raw",async()=> { var f=new Fixture();var old=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]);var source=await f.Backen… |
| 22 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 22 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 22 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.002,.003){IsDesignCoordinate=true} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 22 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 22 | local-declaration | 지역 변수를 선언합니다: var old=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]); |
| 22 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: old=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 23 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 23 | await | 비동기 완료를 기다립니다: await Task.Delay(2) |
| 23 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.014,-.009){IsDesignCoordinate=true}]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(2) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.014,-.009){IsDesignCoordinate=true}]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.014,-.009){IsDesignCoordinate=true} |
| 23 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 23 | local-declaration | 지역 변수를 선언합니다: var latest=await f.Offsets.SaveNew("QA",[new(1,"A1",.014,-.009){IsDesignCoordinate=true}]); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: latest=await f.Offsets.SaveNew("QA",[new(1,"A1",.014,-.009){IsDesignCoordinate=true}]) |
| 24 | assignment | 값을 대상에 대입합니다: latest=await f.Offsets.LoadLatest("QA") |
| 24 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 25 | await | 비동기 완료를 기다립니다: await f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(point=>point.ShotNo==1) |
| 25 | local-declaration | 지역 변수를 선언합니다: var final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))!; |
| 25 | local-declaration | 지역 변수를 선언합니다: var key=source.Points.First(point=>point.ShotNo==1).Key; |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))! |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: key=source.Points.First(point=>point.ShotNo==1).Key |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.FilePath==latest.FilePath&&final.FileName==latest.FileName&&final.SavedAt==latest.SavedAt&&final.ContentSha256==latest.ContentSha256&&final.RowCount==1) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.ValuesByPointKey[key]==new ST_MANUAL_OFFSET(14,-9)&&source.Values[key]==new ST_MANUAL_OFFSET(2,3)&&System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(14,-9) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(2,3) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 29 | await | 비동기 완료를 기다립니다: await Check("final_native_read_does_not_mutate_live_adapter_or_authorize_old_revision",async()=> { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]);var source=await f.Backend.LoadA |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_read_does_not_mutate_live_adapter_or_authorize_old_revision",async()=> { var f=new Fixture();await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]);var source=await f.Backend.L… |
| 31 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 31 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 31 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.002,.003){IsDesignCoordinate=true} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 31 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 31 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 32 | local-declaration | 지역 변수를 선언합니다: var names=new[]{"_recipe","_latest","_parameters","_targets","_plans","_shots","_baseline","_resultCache"}; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: names=new[]{"_recipe","_latest","_parameters","_targets","_plans","_shots","_baseline","_resultCache"} |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Select(name=>typeof(CManualInspectionBackend).GetField(name,BindingFlags.Instance&#124;BindingFlags.NonPublic)!).ToArray() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: names.Select(name=>typeof(CManualInspectionBackend).GetField(name,BindingFlags.Instance&#124;BindingFlags.NonPublic)!) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetField(name,BindingFlags.Instance&#124;BindingFlags.NonPublic) |
| 33 | local-declaration | 지역 변수를 선언합니다: var fields=names.Select(name=>typeof(CManualInspectionBackend).GetField(name,BindingFlags.Instance&#124;BindingFlags.NonPublic)!).ToArray(); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: fields=names.Select(name=>typeof(CManualInspectionBackend).GetField(name,BindingFlags.Instance&#124;BindingFlags.NonPublic)!).ToArray() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Select(field=>field.GetValue(f.Backend)).ToArray() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Select(field=>field.GetValue(f.Backend)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.GetValue(f.Backend) |
| 34 | local-declaration | 지역 변수를 선언합니다: var before=fields.Select(field=>field.GetValue(f.Backend)).ToArray(); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: before=fields.Select(field=>field.GetValue(f.Backend)).ToArray() |
| 35 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 35 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.011,.012){IsDesignCoordinate=true}]) |
| 35 | await | 비동기 완료를 기다립니다: await f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.011,.012){IsDesignCoordinate=true}]) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.011,.012){IsDesignCoordinate=true} |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fields.Select((field,index)=>ReferenceEquals(before[index],field.GetValue(f.Backend))).All(value=>value)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Select((field,index)=>ReferenceEquals(before[index],field.GetValue(f.Backend))).All(value=>value) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Select((field,index)=>ReferenceEquals(before[index],field.GetValue(f.Backend))) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(before[index],field.GetValue(f.Backend)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.GetValue(f.Backend) |
| 37 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.EnsureCurrentAsync(source,default)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.EnsureCurrentAsync(source,default)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.EnsureCurrentAsync(source,default) |
| 39 | await | 비동기 완료를 기다립니다: await Check("final_native_read_distinguishes_real_zero_init_and_missing_row",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true},new(1,"A2",0,0){IsDesignCoordinate=true, |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_read_distinguishes_real_zero_init_and_missing_row",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true},new(1,"A2",0,0){IsDesignCoordinate=t… |
| 41 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 41 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 41 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 41 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true},new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true},new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",0,0){IsDesignCoordinate=true} |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 41 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 41 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true},new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",0,0){IsDesignCoordinate=true},new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}]) |
| 42 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 42 | await | 비동기 완료를 기다립니다: await f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 42 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 42 | local-declaration | 지역 변수를 선언합니다: var final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))!; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))! |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(point=>point.Row==0&&point.Column==0) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(point=>point.Row==1&&point.Column==0) |
| 43 | local-declaration | 지역 변수를 선언합니다: var real=source.Points.Single(point=>point.Row==0&&point.Column==0); |
| 43 | local-declaration | 지역 변수를 선언합니다: var init=source.Points.Single(point=>point.Row==1&&point.Column==0); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: real=source.Points.Single(point=>point.Row==0&&point.Column==0) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: init=source.Points.Single(point=>point.Row==1&&point.Column==0) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.AppliedPointKeys.Contains(real.Key) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.InitializedOffsetKeys.Contains(real.OffsetKey) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.RowCount==2&&final.InitializedRowCount==1&&final.AppliedPointKeys.Contains(real.Key)&&!final.InitializedOffsetKeys.Contains(real.OffsetKey) &&final.InitializedOffsetKeys.Contains(init.OffsetKey)&&final.ValuesB… |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.InitializedOffsetKeys.Contains(init.OffsetKey) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: final.ValuesByPointKey.Values.All(value=>value==ST_MANUAL_OFFSET.Zero) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.FilePath==saved.FilePath) |
| 48 | await | 비동기 완료를 기다립니다: await Check("final_export_reloads_latest_full_model_from_filtered_old_workspace",async()=> { var f=new Fixture(settingOverrides:new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_FIRST_BEAM_OFFSET_X"]="0.012"}); await f.Offsets.SaveNew( |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_export_reloads_latest_full_model_from_filtered_old_workspace",async()=> { var f=new Fixture(settingOverrides:new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_FIRST_BEAM_OFFSET_X"]="0.012"}); await f.Offsets.Save… |
| 50 | assignment | 값을 대상에 대입합니다: ["H01_DEFAULT_OFFSET_X"]="0.025" |
| 50 | assignment | 값을 대상에 대입합니다: ["H01_FIRST_BEAM_OFFSET_X"]="0.012" |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_FIRST_BEAM_OFFSET_X"]="0.012"}) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_FIRST_BEAM_OFFSET_X"]="0.012"} |
| 50 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_FIRST_BEAM_OFFSET_X"]="0.012"}); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["H01_DEFAULT_OFFSET_X"]="0.025",["H01_FIRST_BEAM_OFFSET_X"]="0.012"}) |
| 51 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 51 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 51 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.002,.003){IsDesignCoordinate=true} |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 51 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 52 | assignment | 값을 대상에 대입합니다: Points=source.Points.Take(1).ToArray() |
| 52 | assignment | 값을 대상에 대입합니다: Values=source.Values.Take(1).ToDictionary(pair=>pair.Key,pair=>pair.Value) |
| 52 | assignment | 값을 대상에 대입합니다: SourcePath="historical-work-file.csv" |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Take(1).ToArray() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Take(1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Values.Take(1).ToDictionary(pair=>pair.Key,pair=>pair.Value) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Values.Take(1) |
| 52 | local-declaration | 지역 변수를 선언합니다: var subset=source with { Points=source.Points.Take(1).ToArray(),Values=source.Values.Take(1).ToDictionary(pair=>pair.Key,pair=>pair.Value),SourcePath="historical-work-file.csv" }; |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: subset=source with { Points=source.Points.Take(1).ToArray(),Values=source.Values.Take(1).ToDictionary(pair=>pair.Key,pair=>pair.Value),SourcePath="historical-work-file.csv" } |
| 53 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 53 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.021,-.008){IsDesignCoordinate=true}]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.021,-.008){IsDesignCoordinate=true}]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.021,-.008){IsDesignCoordinate=true} |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"final.json") |
| 53 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.021,-.008){IsDesignCoordinate=true}]); |
| 53 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"final.json"); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.021,-.008){IsDesignCoordinate=true}]) |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"final.json") |
| 54 | await | 비동기 완료를 기다립니다: await f.Backend.ExportFinalOffsetBundleAsync(subset,path,default) |
| 54 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportFinalOffsetBundleAsync(subset,path,default) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 54 | local-declaration | 지역 변수를 선언합니다: var final=(await f.Backend.ExportFinalOffsetBundleAsync(subset,path,default))!; |
| 54 | local-declaration | 지역 변수를 선언합니다: var bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: final=(await f.Backend.ExportFinalOffsetBundleAsync(subset,path,default))! |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.OffsetKey).Distinct().Count() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.OffsetKey).Distinct() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.OffsetKey) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!bundle.IsDraft&&bundle.Points.Count==source.Points.Count&&bundle.ReviewRows.Count==source.Points.Select(point=>point.OffsetKey).Distinct().Count() &&bundle.ActiveOffsetFileName==saved.FileName&&bundle.ActiveOffsetC… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.ReviewRows.Single(row=>row.ShotId=="A1") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.ReviewRows.Single(row=>row.ShotId=="A1") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(bundle.ReviewRows.Single(row=>row.ShotId=="A1").XMm==.021&&bundle.ReviewRows.Single(row=>row.ShotId=="A1").YMm==-.008 &&bundle.ProtectedParameters["H01_DEFAULT_OFFSET_X"]=="0.025"&&bundle.ProtectedParameters["H01_FI… |
| 59 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.ValuesByPointKey.Count==source.Points.Count&&(await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 61 | await | 비동기 완료를 기다립니다: await Check("final_export_preserves_hidden_historical_rows_and_original_csv",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.005,.006){IsDesignCoordinate=true},new(99,"Z99",.017,-.019){IsDesignC |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_export_preserves_hidden_historical_rows_and_original_csv",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.005,.006){IsDesignCoordinate=true},new(99,"Z99",.017,-.019){IsDes… |
| 63 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 63 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=false |
| 63 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.005,.006){IsDesignCoordinate=true},new(99,"Z99",.017,-.019){IsDesignCoordinate=false}]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.005,.006){IsDesignCoordinate=true},new(99,"Z99",.017,-.019){IsDesignCoordinate=false}]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.005,.006){IsDesignCoordinate=true} |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"Z99",.017,-.019){IsDesignCoordinate=false} |
| 63 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 63 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.005,.006){IsDesignCoordinate=true},new(99,"Z99",.017,-.019){IsDesignCoordinate=false}]); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.005,.006){IsDesignCoordinate=true},new(99,"Z99",.017,-.019){IsDesignCoordinate=false}]) |
| 64 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"final-history.json") |
| 64 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(saved.FilePath); |
| 64 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 64 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"final-history.json"); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(saved.FilePath) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"final-history.json") |
| 65 | await | 비동기 완료를 기다립니다: await f.Backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 65 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 65 | local-declaration | 지역 변수를 선언합니다: var bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: bundle=CManualInspectionOffsetBundle.Deserialize(await System.IO.File.ReadAllTextAsync(path)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(bundle.RetainedHistoricalRows.Any(row=>row.CellNo==99&&row.ShotId=="Z99"&&row.XMm==.017&&row.YMm==-.019&&!row.IsDesignCoordinate)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: bundle.RetainedHistoricalRows.Any(row=>row.CellNo==99&&row.ShotId=="Z99"&&row.XMm==.017&&row.YMm==-.019&&!row.IsDesignCoordinate) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 69 | await | 비동기 완료를 기다립니다: await Check("final_native_same_path_same_stamp_replacement_refreshes_sha_and_value",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]);var source=await f.Backen |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_same_path_same_stamp_replacement_refreshes_sha_and_value",async()=> { var f=new Fixture();var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]);var source=await f.Ba… |
| 71 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 71 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 71 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.002,.003){IsDesignCoordinate=true} |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 71 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 71 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]); |
| 71 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(1,"A1",.002,.003){IsDesignCoordinate=true}]) |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 72 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 72 | local-declaration | 지역 변수를 선언합니다: var stamp=System.IO.File.GetLastWriteTimeUtc(saved.FilePath); |
| 72 | local-declaration | 지역 변수를 선언합니다: var text=await System.IO.File.ReadAllTextAsync(saved.FilePath); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: stamp=System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: text=await System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 73 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(saved.FilePath,text.Replace("0.002000","0.007000",StringComparison.Ordinal)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(saved.FilePath,text.Replace("0.002000","0.007000",StringComparison.Ordinal)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Replace("0.002000","0.007000",StringComparison.Ordinal) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.SetLastWriteTimeUtc(saved.FilePath,stamp) |
| 74 | await | 비동기 완료를 기다립니다: await f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 74 | local-declaration | 지역 변수를 선언합니다: var final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))!; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))! |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.ContentSha256!=saved.ContentSha256&&final.FilePath==saved.FilePath&&final.ValuesByPointKey[source.Points.Single(point=>point.ShotNo==1).Key].XUm==7) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(point=>point.ShotNo==1) |
| 77 | await | 비동기 완료를 기다립니다: await Check("final_native_model_coordinate_run_and_geometry_mismatch_are_rejected",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default); foreach(var bad in new[]{source with { Context=source.Context w |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_model_coordinate_run_and_geometry_mismatch_are_rejected",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default); foreach(var bad in new[]{source with { Context=source.Conte… |
| 79 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 79 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 79 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 80 | assignment | 값을 대상에 대입합니다: Context=source.Context with { RecipeId="OTHER" } |
| 80 | assignment | 값을 대상에 대입합니다: RecipeId="OTHER" |
| 80 | assignment | 값을 대상에 대입합니다: Context=source.Context with { RunId="OTHER" } |
| 80 | assignment | 값을 대상에 대입합니다: RunId="OTHER" |
| 80 | foreach | 컬렉션 요소를 순회합니다: foreach (var bad in new[]{source with { Context=source.Context with { RecipeId="OTHER" } },source with { Context=source.Context with { RunId="OTHER" } }, source with { Context=source.Context with { CoordinateSignature="OTHER" } }, |
| 81 | assignment | 값을 대상에 대입합니다: Context=source.Context with { CoordinateSignature="OTHER" } |
| 81 | assignment | 값을 대상에 대입합니다: CoordinateSignature="OTHER" |
| 81 | assignment | 값을 대상에 대입합니다: ShiftOffsetXmm=1 |
| 82 | assignment | 값을 대상에 대입합니다: Points=source.Points.Select((point,index)=>index==0?point with { XMm=point.XMm+1 }:point).ToArray() |
| 82 | assignment | 값을 대상에 대입합니다: XMm=point.XMm+1 |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select((point,index)=>index==0?point with { XMm=point.XMm+1 }:point).ToArray() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select((point,index)=>index==0?point with { XMm=point.XMm+1 }:point) |
| 82 | conditional-expression | 조건에 따라 결과식을 선택합니다: index==0?point with { XMm=point.XMm+1 }:point |
| 83 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ReadSavedOffsetSnapshotAsync(bad,default)) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ReadSavedOffsetSnapshotAsync(bad,default)) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(bad,default) |
| 84 | assignment | 값을 대상에 대입합니다: f.Selected="OTHER" |
| 84 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ExportFinalOffsetBundleAsync(source,path,default)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"must-not-export.json") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ExportFinalOffsetBundleAsync(source,path,default)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!System.IO.File.Exists(path)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 84 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"must-not-export.json"); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"must-not-export.json") |
| 86 | await | 비동기 완료를 기다립니다: await Check("final_native_reads_do_not_call_operation_guard_or_write_recipe",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var guards=0; var backend=new CManualInspectionBackend(f.Review,new(ne |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_reads_do_not_call_operation_guard_or_write_recipe",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default);var guards=0; var backend=new CManualInspectionBackend(f.Review,ne… |
| 88 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 88 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 88 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 88 | local-declaration | 지역 변수를 선언합니다: var guards=0; |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: guards=0 |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionBackend(f.Review,new(new RecipesFile(f)),f.Settings,f.Results,f.Offsets,()=>f.Selected,null,()=>{guards++;throw new Exception("device guard must not execute");}) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new RecipesFile(f)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipesFile(f) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Exception("device guard must not execute") |
| 89 | local-declaration | 지역 변수를 선언합니다: var backend=new CManualInspectionBackend(f.Review,new(new RecipesFile(f)),f.Settings,f.Results,f.Offsets,()=>f.Selected,null,()=>{guards++;throw new Exception("device guard must not execute");}); |
| 89 | throw | 예외를 발생/전달합니다: throw new Exception("device guard must not execute"); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: backend=new CManualInspectionBackend(f.Review,new(new RecipesFile(f)),f.Settings,f.Results,f.Offsets,()=>f.Selected,null,()=>{guards++;throw new Exception("device guard must not execute");}) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.Recipe) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.SettingRows) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"final-readonly.json") |
| 90 | local-declaration | 지역 변수를 선언합니다: var recipe=JsonSerializer.Serialize(f.Recipe); |
| 90 | local-declaration | 지역 변수를 선언합니다: var settings=JsonSerializer.Serialize(f.SettingRows); |
| 90 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"final-readonly.json"); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: recipe=JsonSerializer.Serialize(f.Recipe) |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: settings=JsonSerializer.Serialize(f.SettingRows) |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"final-readonly.json") |
| 91 | await | 비동기 완료를 기다립니다: await backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 91 | await | 비동기 완료를 기다립니다: await backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 92 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(guards==0&&JsonSerializer.Serialize(f.Recipe)==recipe&&JsonSerializer.Serialize(f.SettingRows)==settings&&(await f.Offsets.LoadLatest("QA")).FilePath=="") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.Recipe) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(f.SettingRows) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 94 | await | 비동기 완료를 기다립니다: await Check("final_native_watch_roots_include_all_declared_result_roots_and_offset_store",async()=> { var f=new Fixture();var results=new ExtraResultRoots(f.Root);var backend=new CManualInspectionBackend(f.Review,new(new RecipesFi |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_watch_roots_include_all_declared_result_roots_and_offset_store",async()=> { var f=new Fixture();var results=new ExtraResultRoots(f.Root);var backend=new CManualInspectionBackend(f.Review,new(new Recip… |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ExtraResultRoots(f.Root) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionBackend(f.Review,new(new RecipesFile(f)),f.Settings,results,f.Offsets,()=>f.Selected,null,()=>{}) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new RecipesFile(f)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipesFile(f) |
| 96 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 96 | local-declaration | 지역 변수를 선언합니다: var results=new ExtraResultRoots(f.Root); |
| 96 | local-declaration | 지역 변수를 선언합니다: var backend=new CManualInspectionBackend(f.Review,new(new RecipesFile(f)),f.Settings,results,f.Offsets,()=>f.Selected,null,()=>{}); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: results=new ExtraResultRoots(f.Root) |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: backend=new CManualInspectionBackend(f.Review,new(new RecipesFile(f)),f.Settings,results,f.Offsets,()=>f.Selected,null,()=>{}) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(backend.WatchRoots.Count==4&&results.SearchRootPaths.All(path=>backend.WatchRoots.Contains(path,StringComparer.OrdinalIgnoreCase))&&backend.WatchRoots.Contains(f.Offsets.RootPath,StringComparer.OrdinalIgnoreCase)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results.SearchRootPaths.All(path=>backend.WatchRoots.Contains(path,StringComparer.OrdinalIgnoreCase)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.WatchRoots.Contains(path,StringComparer.OrdinalIgnoreCase) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.WatchRoots.Contains(f.Offsets.RootPath,StringComparer.OrdinalIgnoreCase) |
| 99 | await | 비동기 완료를 기다립니다: await Check("final_native_unassigned_legacy_scanner_row_is_never_guessed_as_head1_design",async()=> { var f=new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}); var target=f.Review.Crea |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("final_native_unassigned_legacy_scanner_row_is_never_guessed_as_head1_design",async()=> { var f=new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}); var target=f.Review.… |
| 101 | assignment | 값을 대상에 대입합니다: ["H01_AK_POSITION_X"]="1000" |
| 101 | assignment | 값을 대상에 대입합니다: ["H01_SCAN_FIELD_WIDTH_X"]="1" |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"} |
| 101 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["H01_AK_POSITION_X"]="1000",["H01_SCAN_FIELD_WIDTH_X"]="1"}) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11).Points.First(point=>point.HeadNo==0) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 102 | local-declaration | 지역 변수를 선언합니다: var target=f.Review.CreateAllPlan(f.Recipe,11).Points.First(point=>point.HeadNo==0); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: target=f.Review.CreateAllPlan(f.Recipe,11).Points.First(point=>point.HeadNo==0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 103 | local-declaration | 지역 변수를 선언합니다: var name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: name=CReviewShotNameFormatter.ToMatrixName(target.ShotNo,target.PixelCountX) |
| 104 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=false |
| 104 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(target.CellNo,name,.004,.002){IsDesignCoordinate=false} |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 104 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]); |
| 104 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(saved.FilePath); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=false}]) |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(saved.FilePath) |
| 105 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"invalid-head-final.json") |
| 105 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 105 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"invalid-head-final.json"); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"invalid-head-final.json") |
| 106 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ReadSavedOffsetSnapshotAsync(source,default)) |
| 106 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ExportFinalOffsetBundleAsync(source,path,default)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ReadSavedOffsetSnapshotAsync(source,default)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ExportFinalOffsetBundleAsync(source,path,default)) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!System.IO.File.Exists(path)&&System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes)) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 108 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 108 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=true}]) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=true}]) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(target.CellNo,name,.004,.002){IsDesignCoordinate=true} |
| 108 | local-declaration | 지역 변수를 선언합니다: var design=await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=true}]); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: design=await f.Offsets.SaveNew("QA",[new(target.CellNo,name,.004,.002){IsDesignCoordinate=true}]) |
| 109 | await | 비동기 완료를 기다립니다: await f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ReadSavedOffsetSnapshotAsync(source,default) |
| 109 | local-declaration | 지역 변수를 선언합니다: var final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))!; |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: final=(await f.Backend.ReadSavedOffsetSnapshotAsync(source,default))! |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.FilePath==design.FilePath&&final.ValuesByPointKey[source.Points.Single(point=>point.ShotNo==target.ShotNo).Key]==new ST_MANUAL_OFFSET(4,2)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(point=>point.ShotNo==target.ShotNo) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(4,2) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(final.InitializedOffsetKeys.Count==source.Points.Select(point=>point.OffsetKey).Distinct().Count()-1) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.OffsetKey).Distinct().Count() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.OffsetKey).Distinct() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(point=>point.OffsetKey) |
| 112 | await | 비동기 완료를 기다립니다: await f.Backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportFinalOffsetBundleAsync(source,path,default) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.Exists(path)) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunFinalOffsetSnapshotChecks"]
 N0["L80 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L118–118

[tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ExtraResultRoots.RootPath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:11501:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 118 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root,"Review") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SearchRootPaths` · L119–119

[tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Program.ExtraResultRoots.SearchRootPaths |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:11501:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 119 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 119 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root,"ReviewResult") |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root,"InspectionArchive") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Load` · L120–120

[tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Program.ExtraResultRoots.Load(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:11501:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 120 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 120 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L121–121

[tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs#L121-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ExtraResultRoots.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs:11501:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| result | Drilling.Common.Review.ST_REVIEW_RESULT_DATA | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 121 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 121 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/FinalOffsetSnapshotCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
