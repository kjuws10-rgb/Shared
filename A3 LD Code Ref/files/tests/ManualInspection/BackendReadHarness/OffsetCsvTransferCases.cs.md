# tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | b60d9cd03609bf2d3ca0fadc6d69737d2969ca8bcfe8eea92da7bb65ed1bd1a4 |
| 파일 분류 | code |
| 원본 크기/행 | 16,043 bytes / 189 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/bd41feaee2f8ba394aef.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 10–189 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunOffsetCsvTransferChecks | MethodDeclaration | L12–188 | System.Threading.Tasks.Task Program.RunOffsetCsvTransferChecks() |
| Saved | LocalFunctionStatement | L14–22 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource Source, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Saved)> Saved() |
| ExportCopy | LocalFunctionStatement | L23–24 | System.Threading.Tasks.Task ExportCopy(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, string, bool) |
| At | LocalFunctionStatement | L25–26 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT At(Drilling.UI.Menu.Menus.CManualInspectionSource, string) |
| Selected | LocalFunctionStatement | L111–121 | string Selected() |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunOffsetCsvTransferChecks` · L12–188

[tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:12–188](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L12-L188)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunOffsetCsvTransferChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | Check | candidate | OverloadResolutionFailure |
| 29 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 30 | f.Backend.ExportCurrentOffsetCsvAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | System.IO.File.ReadAllBytes(target).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 31 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 31 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 32 | CReviewOffsetFile.ReadSnapshotFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:933 |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | copy.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | copy.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 34 | copy.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | copy.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 35 | copy.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | copy.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 36 | saved.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.Single<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>(System.Func<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, bool>) |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 40 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 40 | Path.GetFileNameWithoutExtension | resolved | string? System.IO.Path.GetFileNameWithoutExtension(string?) |
| 41 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 42 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | System.IO.File.ReadAllBytes(target).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 43 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 43 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 45 | Check | candidate | OverloadResolutionFailure |
| 47 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 47 | System.IO.File.GetLastWriteTimeUtc | resolved | System.DateTime System.IO.File.GetLastWriteTimeUtc(string) |
| 48 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 48 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 48 | System.IO.File.GetLastWriteTimeUtc | resolved | System.DateTime System.IO.File.GetLastWriteTimeUtc(string) |
| 50 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 50 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 53 | Check | candidate | OverloadResolutionFailure |
| 55 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 55 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 56 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 57 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 57 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 59 | Check | candidate | OverloadResolutionFailure |
| 61 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 61 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 62 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 64 | Check | candidate | OverloadResolutionFailure |
| 66 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 66 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 67 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 68 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | System.IO.File.ReadAllBytes(target).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 68 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 68 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 72 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 74 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare) |
| 75 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | True | candidate | OverloadResolutionFailure |
| 76 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 76 | Directory.GetFiles(f.Root,"*.tmp").Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 76 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 79 | Check | candidate | OverloadResolutionFailure |
| 81 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 81 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 81 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 82 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 82 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 83 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 83 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 83 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 84 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | True | candidate | OverloadResolutionFailure |
| 84 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 85 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 87 | Check | candidate | OverloadResolutionFailure |
| 89 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 89 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 89 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 90 | new ProcessStartInfo | resolved | System.Diagnostics.ProcessStartInfo.ProcessStartInfo(string) |
| 90 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string, string) |
| 90 | Environment.GetFolderPath | resolved | string System.Environment.GetFolderPath(System.Environment.SpecialFolder) |
| 92 | start.ArgumentList.Add | resolved | void System.Collections.ObjectModel.Collection<string>.Add(string) |
| 94 | Process.Start | resolved | System.Diagnostics.Process? System.Diagnostics.Process.Start(System.Diagnostics.ProcessStartInfo) |
| 94 | process.WaitForExitAsync | resolved | System.Threading.Tasks.Task System.Diagnostics.Process.WaitForExitAsync(System.Threading.CancellationToken) |
| 94 | True | candidate | OverloadResolutionFailure |
| 95 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 95 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 97 | Check | candidate | OverloadResolutionFailure |
| 99 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 99 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 99 | cancel.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 100 | f.Backend.ExportCurrentOffsetCsvAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 102 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | True | candidate | OverloadResolutionFailure |
| 102 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 102 | Directory.GetFiles(f.Root,"*.tmp").Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 102 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 104 | Check | candidate | OverloadResolutionFailure |
| 108 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 108 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 109 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 109 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 110 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 110 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 122 | new CManualInspectionBackend | candidate | NotCreatable |
| 122 | new Drilling.Common.Managers.CRecipeManager | resolved | Drilling.Common.Managers.CRecipeManager.CRecipeManager(Drilling.Common.Managers.CRecipeFileBase) · Drilling.Common/Managers/CRecipeManager.cs:11 |
| 122 | new RecipesFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | backend.ExportCurrentOffsetCsvAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | True | candidate | OverloadResolutionFailure |
| 128 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 129 | True | candidate | OverloadResolutionFailure |
| 129 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 129 | System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual | resolved | bool System.ReadOnlySpan<byte>.SequenceEqual<byte>(System.ReadOnlySpan<byte>) |
| 129 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 130 | True | candidate | OverloadResolutionFailure |
| 130 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 133 | Check | candidate | OverloadResolutionFailure |
| 135 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 136 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | True | candidate | OverloadResolutionFailure |
| 136 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 138 | Check | candidate | OverloadResolutionFailure |
| 140 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 140 | ExportCopy | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | True | candidate | OverloadResolutionFailure |
| 143 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 144 | True | candidate | OverloadResolutionFailure |
| 144 | f.Backend.ImportedInitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 144 | f.Backend.ImportedInitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 144 | f.Backend.ImportedInitializedOffsetKeys.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<string>.Contains(string) |
| 145 | True | candidate | OverloadResolutionFailure |
| 145 | f.Backend.ImportedOffsetDescription.Contains | resolved | bool string.Contains(string) |
| 145 | f.Backend.ImportedOffsetDescription.Contains | resolved | bool string.Contains(string) |
| 145 | f.Backend.ImportedOffsetDescription.Contains | resolved | bool string.Contains(string) |
| 146 | True | candidate | OverloadResolutionFailure |
| 146 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 148 | Check | candidate | OverloadResolutionFailure |
| 150 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 150 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 151 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 152 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | At | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | True | candidate | OverloadResolutionFailure |
| 152 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 153 | True | candidate | OverloadResolutionFailure |
| 153 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 155 | Check | candidate | OverloadResolutionFailure |
| 157 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 157 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | f.Backend.ImportOffsetBundleAsync | candidate | OverloadResolutionFailure |
| 161 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 161 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 162 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | True | candidate | OverloadResolutionFailure |
| 164 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 166 | Check | candidate | OverloadResolutionFailure |
| 168 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 175 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 175 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | Check | candidate | OverloadResolutionFailure |
| 179 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 179 | CReviewOffsetFile.ReadSnapshotFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Drilling.File.ReviewOffset.CReviewOffsetFile.ReadSnapshotFile(string, string, System.Threading.CancellationToken) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:933 |
| 180 | True | candidate | OverloadResolutionFailure |
| 180 | raw.Rows.SequenceEqual | candidate | OverloadResolutionFailure |
| 181 | True | candidate | OverloadResolutionFailure |
| 181 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 183 | Check | candidate | OverloadResolutionFailure |
| 185 | Saved | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 185 | f.Backend.ExportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | f.Backend.ImportOffsetBundleAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | True | candidate | OverloadResolutionFailure |
| 186 | imported.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.All<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 186 | f.Backend.ImportedOffsetDescription.Contains | resolved | bool string.Contains(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | await | 비동기 완료를 기다립니다: await Check("offset_csv_export_preserves_original_bytes_sha_headers_space_state_and_hidden_rows",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"user files","renamed.csv"); var result=await f.Backend.Expor |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_export_preserves_original_bytes_sha_headers_space_state_and_hidden_rows",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"user files","renamed.csv"); var result=await f.Backend.E… |
| 29 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 29 | await | 비동기 완료를 기다립니다: await Saved() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"user files","renamed.csv") |
| 29 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"user files","renamed.csv"); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"user files","renamed.csv") |
| 30 | await | 비동기 완료를 기다립니다: await f.Backend.ExportCurrentOffsetCsvAsync(s,target,default) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportCurrentOffsetCsvAsync(s,target,default) |
| 30 | local-declaration | 지역 변수를 선언합니다: var result=await f.Backend.ExportCurrentOffsetCsvAsync(s,target,default); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: result=await f.Backend.ExportCurrentOffsetCsvAsync(s,target,default) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(target).SequenceEqual(System.IO.File.ReadAllBytes(saved.FilePath))) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(target).SequenceEqual(System.IO.File.ReadAllBytes(saved.FilePath)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(target) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetFile.ReadSnapshotFile("QA",target) |
| 32 | local-declaration | 지역 변수를 선언합니다: var copy=CReviewOffsetFile.ReadSnapshotFile("QA",target); |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: copy=CReviewOffsetFile.ReadSnapshotFile("QA",target) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result!.ContentSha256==copy.ContentSha256&&copy.Rows.Count==4&&copy.Rows.Single(r=>r.CellId==99).ReviewOffsetX==.234567) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.Rows.Single(r=>r.CellId==99) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!copy.Rows.Single(r=>r.CellId==99).IsDesignCoordinate&&copy.Rows.Single(r=>r.ShotId=="A2").IsMeasurementOffsetInitialized) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.Rows.Single(r=>r.CellId==99) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.Rows.Single(r=>r.ShotId=="A2") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!copy.Rows.Single(r=>r.ShotId=="B1").IsMeasurementOffsetInitialized&&copy.Rows.Single(r=>r.ShotId=="B1").ReviewOffsetX==0) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.Rows.Single(r=>r.ShotId=="B1") |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.Rows.Single(r=>r.ShotId=="B1") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copy.HasMeasurementStateMetadata&&copy.Rows.Single(r=>r.ShotId=="A2").MeasurementInitializedAt==saved.Rows.Single(r=>r.ShotId=="A2").MeasurementInitializedAt) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: copy.Rows.Single(r=>r.ShotId=="A2") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.Rows.Single(r=>r.ShotId=="A2") |
| 38 | await | 비동기 완료를 기다립니다: await Check("offset_csv_safe_export_name_in_current_folder_never_activates_and_future_writer_still_succeeds",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(Path.GetDirectoryName(saved.FilePath)!,Path.GetFileNameW |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_safe_export_name_in_current_folder_never_activates_and_future_writer_still_succeeds",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(Path.GetDirectoryName(saved.FilePath)!,Path.GetFileN… |
| 40 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 40 | await | 비동기 완료를 기다립니다: await Saved() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetDirectoryName(saved.FilePath)!,Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv") |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(saved.FilePath) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileNameWithoutExtension(saved.FileName) |
| 40 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(Path.GetDirectoryName(saved.FilePath)!,Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv"); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(Path.GetDirectoryName(saved.FilePath)!,Path.GetFileNameWithoutExtension(saved.FileName)+"_export.csv") |
| 41 | await | 비동기 완료를 기다립니다: await ExportCopy(f,s,target) |
| 41 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 42 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",saved.Rows) |
| 42 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",saved.Rows) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.FilePath!=saved.FilePath&&(await f.Offsets.LoadLatest("QA")).FilePath==next.FilePath) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 42 | local-declaration | 지역 변수를 선언합니다: var next=await f.Offsets.SaveNew("QA",saved.Rows); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: next=await f.Offsets.SaveNew("QA",saved.Rows) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(target).SequenceEqual(System.IO.File.ReadAllBytes(saved.FilePath))) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(target).SequenceEqual(System.IO.File.ReadAllBytes(saved.FilePath)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(target) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 45 | await | 비동기 완료를 기다립니다: await Check("offset_csv_same_active_path_is_verified_no_write_and_other_live_candidate_names_are_refused",async()=> { var(f,s,saved)=await Saved();var bytes=System.IO.File.ReadAllBytes(saved.FilePath);var at=System.IO.File.GetLast |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_same_active_path_is_verified_no_write_and_other_live_candidate_names_are_refused",async()=> { var(f,s,saved)=await Saved();var bytes=System.IO.File.ReadAllBytes(saved.FilePath);var at=System.IO.File.Get… |
| 47 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 47 | await | 비동기 완료를 기다립니다: await Saved() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 47 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(saved.FilePath); |
| 47 | local-declaration | 지역 변수를 선언합니다: var at=System.IO.File.GetLastWriteTimeUtc(saved.FilePath); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(saved.FilePath) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: at=System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 48 | await | 비동기 완료를 기다립니다: await ExportCopy(f,s,saved.FilePath) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,saved.FilePath) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes)&&System.IO.File.GetLastWriteTimeUtc(saved.FilePath)==at) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(bytes) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 49 | foreach | 컬렉션 요소를 순회합니다: foreach (var name in new[]{"20991231_235959_999_reviewoffset.csv","custom_reviewoffset.csv"}) |
| 50 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,Path.Combine(Path.GetDirectoryName(saved.FilePath)!,name),true)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,Path.Combine(Path.GetDirectoryName(saved.FilePath)!,name),true)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,Path.Combine(Path.GetDirectoryName(saved.FilePath)!,name),true) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetDirectoryName(saved.FilePath)!,name) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(saved.FilePath) |
| 51 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 53 | await | 비동기 완료를 기다립니다: await Check("offset_csv_export_refuses_other_timestamp_history_even_with_overwrite_confirmation",async()=> { var(f,_,old)=await Saved();var newer=await f.Offsets.SaveNew("QA",old.Rows);var s=await f.Backend.LoadAsync(null,default) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_export_refuses_other_timestamp_history_even_with_overwrite_confirmation",async()=> { var(f,_,old)=await Saved();var newer=await f.Offsets.SaveNew("QA",old.Rows);var s=await f.Backend.LoadAsync(null,defa… |
| 55 | assignment | 값을 대상에 대입합니다: var(f,_,old)=await Saved() |
| 55 | await | 비동기 완료를 기다립니다: await Saved() |
| 55 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",old.Rows) |
| 55 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",old.Rows) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 55 | local-declaration | 지역 변수를 선언합니다: var newer=await f.Offsets.SaveNew("QA",old.Rows); |
| 55 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 55 | local-declaration | 지역 변수를 선언합니다: var bytes=System.IO.File.ReadAllBytes(old.FilePath); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: newer=await f.Offsets.SaveNew("QA",old.Rows) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: bytes=System.IO.File.ReadAllBytes(old.FilePath) |
| 56 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,old.FilePath,true)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,old.FilePath,true)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,old.FilePath,true) |
| 57 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes)&&(await f.Offsets.LoadLatest("QA")).FilePath==newer.FilePath) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath).SequenceEqual(bytes) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(old.FilePath) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 59 | await | 비동기 완료를 기다립니다: await Check("offset_csv_export_external_timestamp_name_is_allowed_without_modifying_live_latest",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"user files",saved.FileName);await ExportCopy(f,s,target); Tr |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_export_external_timestamp_name_is_allowed_without_modifying_live_latest",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"user files",saved.FileName);await ExportCopy(f,s,target)… |
| 61 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 61 | await | 비동기 완료를 기다립니다: await Saved() |
| 61 | await | 비동기 완료를 기다립니다: await ExportCopy(f,s,target) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"user files",saved.FileName) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target) |
| 61 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"user files",saved.FileName); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"user files",saved.FileName) |
| 62 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.Exists(target)&&(await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(target) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 64 | await | 비동기 완료를 기다립니다: await Check("offset_csv_custom_overwrite_requires_explicit_confirmation_and_replaces_only_copy",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"custom.csv");await System.IO.File.WriteAllTextAsync(target,"p |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_custom_overwrite_requires_explicit_confirmation_and_replaces_only_copy",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"custom.csv");await System.IO.File.WriteAllTextAsync(targe… |
| 66 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 66 | await | 비동기 완료를 기다립니다: await Saved() |
| 66 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(target,"previous user copy") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"custom.csv") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(target,"previous user copy") |
| 66 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"custom.csv"); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"custom.csv") |
| 67 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,target)) |
| 67 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(target) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,target)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await System.IO.File.ReadAllTextAsync(target)=="previous user copy") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(target) |
| 68 | await | 비동기 완료를 기다립니다: await ExportCopy(f,s,target,true) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target,true) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(System.IO.File.ReadAllBytes(target).SequenceEqual(System.IO.File.ReadAllBytes(saved.FilePath))) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(target).SequenceEqual(System.IO.File.ReadAllBytes(saved.FilePath)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(target) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 70 | await | 비동기 완료를 기다립니다: await Check("offset_csv_locked_custom_overwrite_fails_atomically_and_cleans_temporary_copy",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"locked.csv");await System.IO.File.WriteAllTextAsync(target,"previ |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_locked_custom_overwrite_fails_atomically_and_cleans_temporary_copy",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"locked.csv");await System.IO.File.WriteAllTextAsync(target,"p… |
| 72 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 72 | await | 비동기 완료를 기다립니다: await Saved() |
| 72 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(target,"previous retained copy") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"locked.csv") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(target,"previous retained copy") |
| 72 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"locked.csv"); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"locked.csv") |
| 73 | local-declaration | 지역 변수를 선언합니다: bool failed=false; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: failed=false |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(target,FileMode.Open,FileAccess.Read,FileShare.None) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: held=new FileStream(target,FileMode.Open,FileAccess.Read,FileShare.None) |
| 74 | using | 자원 사용과 정리 범위를 지정합니다: using (var held=new FileStream(target,FileMode.Open,FileAccess.Read,FileShare.None)) |
| 75 | assignment | 값을 대상에 대입합니다: failed=true |
| 75 | await | 비동기 완료를 기다립니다: await ExportCopy(f,s,target,true) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target,true) |
| 75 | catch | 지정 예외를 처리합니다: catch (Exception error) when(error is IOException or UnauthorizedAccessException) |
| 75 | try | 예외 처리 범위입니다: try |
| 76 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(target) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(failed&&await System.IO.File.ReadAllTextAsync(target)=="previous retained copy"&&!Directory.GetFiles(f.Root,"*.tmp").Any()) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(target) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(f.Root,"*.tmp").Any() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(f.Root,"*.tmp") |
| 77 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).ContentSha256==saved.ContentSha256) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 79 | await | 비동기 완료를 기다립니다: await Check("offset_csv_export_protects_config_data_state_and_other_project_destinations",async()=> { var(f,s,saved)=await Saved();var other=Path.Combine(f.Root,"other project");Directory.CreateDirectory(Path.Combine(other,".git") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_export_protects_config_data_state_and_other_project_destinations",async()=> { var(f,s,saved)=await Saved();var other=Path.Combine(f.Root,"other project");Directory.CreateDirectory(Path.Combine(other,".g… |
| 81 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 81 | await | 비동기 완료를 기다립니다: await Saved() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"other project") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.Combine(other,".git")) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(other,".git") |
| 81 | local-declaration | 지역 변수를 선언합니다: var other=Path.Combine(f.Root,"other project"); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: other=Path.Combine(f.Root,"other project") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"Config","replace.csv") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Offsets.RootPath,"OTHER_reviewoffset","replace.csv") |
| 82 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in new[]{Path.Combine(f.Root,"Config","replace.csv"),Path.Combine(f.Offsets.RootPath,"OTHER_reviewoffset","replace.csv"), Path.Combine(f.Results.RootPath,"replace.csv"),Path.Combine(f.Backend.StateDirectory,"re |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Results.RootPath,"replace.csv") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"replace.csv") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(other,"replace.csv") |
| 84 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,target,true)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,target,true)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target,true) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!System.IO.File.Exists(target)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(target) |
| 85 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,Path.Combine(f.Root,"wrong.json"))) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,Path.Combine(f.Root,"wrong.json"))) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,Path.Combine(f.Root,"wrong.json")) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"wrong.json") |
| 87 | await | 비동기 완료를 기다립니다: await Check("offset_csv_export_parent_junction_cannot_bypass_operating_folder_guards",async()=> { var(f,s,_)=await Saved();var link=Path.Combine(f.Root,"linked folder");var data=Path.Combine(f.Root,"Data");Directory.CreateDirector |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_export_parent_junction_cannot_bypass_operating_folder_guards",async()=> { var(f,s,_)=await Saved();var link=Path.Combine(f.Root,"linked folder");var data=Path.Combine(f.Root,"Data");Directory.CreateDire… |
| 89 | assignment | 값을 대상에 대입합니다: var(f,s,_)=await Saved() |
| 89 | await | 비동기 완료를 기다립니다: await Saved() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"linked folder") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"Data") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(data) |
| 89 | local-declaration | 지역 변수를 선언합니다: var link=Path.Combine(f.Root,"linked folder"); |
| 89 | local-declaration | 지역 변수를 선언합니다: var data=Path.Combine(f.Root,"Data"); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: link=Path.Combine(f.Root,"linked folder") |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: data=Path.Combine(f.Root,"Data") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.System),"WindowsPowerShell","v1.0","powershell.exe") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.GetFolderPath(Environment.SpecialFolder.System) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ProcessStartInfo(Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.System),"WindowsPowerShell","v1.0","powershell.exe")) {UseShellExecute=false,CreateNoWindow=true,WindowStyle=ProcessWindowStyle.Hidden… |
| 90 | local-declaration | 지역 변수를 선언합니다: var start=new ProcessStartInfo(Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.System),"WindowsPowerShell","v1.0","powershell.exe")) {UseShellExecute=false,CreateNoWindow=true,WindowStyle=ProcessWindowStyle.Hidden |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: start=new ProcessStartInfo(Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.System),"WindowsPowerShell","v1.0","powershell.exe")) {UseShellExecute=false,CreateNoWindow=true,WindowStyle=ProcessWindowStyle.Hidden,Red |
| 91 | assignment | 값을 대상에 대입합니다: UseShellExecute=false |
| 91 | assignment | 값을 대상에 대입합니다: CreateNoWindow=true |
| 91 | assignment | 값을 대상에 대입합니다: WindowStyle=ProcessWindowStyle.Hidden |
| 91 | assignment | 값을 대상에 대입합니다: RedirectStandardOutput=true |
| 91 | assignment | 값을 대상에 대입합니다: RedirectStandardError=true |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: start.ArgumentList.Add(value) |
| 92 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in new[]{"-NoProfile","-NonInteractive","-Command","$ErrorActionPreference='Stop'; New-Item -ItemType Junction -Path $env:A3_CSV_LINK -Target $env:A3_CSV_TARGET &#124; Out-Null"}) |
| 93 | assignment | 값을 대상에 대입합니다: start.Environment["A3_CSV_LINK"]=link |
| 93 | assignment | 값을 대상에 대입합니다: start.Environment["A3_CSV_TARGET"]=data |
| 94 | await | 비동기 완료를 기다립니다: await process.WaitForExitAsync() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Process.Start(start) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: process.WaitForExitAsync() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(process.ExitCode==0) |
| 94 | using-declaration | 정리할 자원을 선언합니다: using var process=Process.Start(start)!; |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: process=Process.Start(start)! |
| 95 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,Path.Combine(link,"escaped.csv"),true)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,Path.Combine(link,"escaped.csv"),true)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,Path.Combine(link,"escaped.csv"),true) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(link,"escaped.csv") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!System.IO.File.Exists(Path.Combine(data,"escaped.csv"))) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(Path.Combine(data,"escaped.csv")) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(data,"escaped.csv") |
| 97 | await | 비동기 완료를 기다립니다: await Check("offset_csv_export_cancel_or_model_switch_leaves_no_new_or_half_written_file",async()=> { var(f,s,_)=await Saved();var target=Path.Combine(f.Root,"cancel.csv");using var cancel=new CancellationTokenSource();cancel.Canc |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_export_cancel_or_model_switch_leaves_no_new_or_half_written_file",async()=> { var(f,s,_)=await Saved();var target=Path.Combine(f.Root,"cancel.csv");using var cancel=new CancellationTokenSource();cancel.… |
| 99 | assignment | 값을 대상에 대입합니다: var(f,s,_)=await Saved() |
| 99 | await | 비동기 완료를 기다립니다: await Saved() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"cancel.csv") |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancel.Cancel() |
| 99 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"cancel.csv"); |
| 99 | using-declaration | 정리할 자원을 선언합니다: using var cancel=new CancellationTokenSource(); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"cancel.csv") |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: cancel=new CancellationTokenSource() |
| 100 | assignment | 값을 대상에 대입합니다: cancelled=true |
| 100 | await | 비동기 완료를 기다립니다: await f.Backend.ExportCurrentOffsetCsvAsync(s,target,cancel.Token) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportCurrentOffsetCsvAsync(s,target,cancel.Token) |
| 100 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 100 | local-declaration | 지역 변수를 선언합니다: bool cancelled=false; |
| 100 | try | 예외 처리 범위입니다: try |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: cancelled=false |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cancelled&&!System.IO.File.Exists(target)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(target) |
| 102 | assignment | 값을 대상에 대입합니다: f.Selected="OTHER" |
| 102 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,target)) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,target)) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!System.IO.File.Exists(target)&&!Directory.GetFiles(f.Root,"*.tmp").Any()) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(target) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(f.Root,"*.tmp").Any() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(f.Root,"*.tmp") |
| 104 | await | 비동기 완료를 기다립니다: await Check("offset_csv_mid_copy_model_switch_or_cancel_preserves_existing_copy_and_removes_temporary",async()=> { foreach(var cancelDuringCopy in new[]{false,true}) { var(f,_,saved)=await Saved();var directory=Path.Combine(f.Root |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_mid_copy_model_switch_or_cancel_preserves_existing_copy_and_removes_temporary",async()=> { foreach(var cancelDuringCopy in new[]{false,true}) { var(f,_,saved)=await Saved();var directory=Path.Combine(f.… |
| 106 | foreach | 컬렉션 요소를 순회합니다: foreach (var cancelDuringCopy in new[]{false,true}) |
| 108 | assignment | 값을 대상에 대입합니다: var(f,_,saved)=await Saved() |
| 108 | await | 비동기 완료를 기다립니다: await Saved() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"during copy") |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(directory) |
| 108 | local-declaration | 지역 변수를 선언합니다: var directory=Path.Combine(f.Root,"during copy"); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: directory=Path.Combine(f.Root,"during copy") |
| 109 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(destination,"existing user copy retained") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory,"chosen.csv") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(destination,"existing user copy retained") |
| 109 | local-declaration | 지역 변수를 선언합니다: var destination=Path.Combine(directory,"chosen.csv"); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: destination=Path.Combine(directory,"chosen.csv") |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 110 | local-declaration | 지역 변수를 선언합니다: var original=System.IO.File.ReadAllBytes(saved.FilePath); |
| 110 | local-declaration | 지역 변수를 선언합니다: var triggered=false; |
| 110 | using-declaration | 정리할 자원을 선언합니다: using var cancellation=new CancellationTokenSource(); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: original=System.IO.File.ReadAllBytes(saved.FilePath) |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: cancellation=new CancellationTokenSource() |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: triggered=false |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Drilling.Common.Managers.CRecipeManager(new RecipesFile(f)) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipesFile(f) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionBackend(f.Review,new Drilling.Common.Managers.CRecipeManager(new RecipesFile(f)), f.Settings,f.Results,f.Offsets,Selected,null,()=>{}) |
| 122 | local-declaration | 지역 변수를 선언합니다: var backend=new CManualInspectionBackend(f.Review,new Drilling.Common.Managers.CRecipeManager(new RecipesFile(f)), f.Settings,f.Results,f.Offsets,Selected,null,()=>{}); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: backend=new CManualInspectionBackend(f.Review,new Drilling.Common.Managers.CRecipeManager(new RecipesFile(f)), f.Settings,f.Results,f.Offsets,Selected,null,()=>{}) |
| 124 | await | 비동기 완료를 기다립니다: await backend.LoadAsync(null,default) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.LoadAsync(null,default) |
| 124 | local-declaration | 지역 변수를 선언합니다: var source=await backend.LoadAsync(null,default); |
| 124 | local-declaration | 지역 변수를 선언합니다: var refused=false; |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: source=await backend.LoadAsync(null,default) |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: refused=false |
| 125 | await | 비동기 완료를 기다립니다: await backend.ExportCurrentOffsetCsvAsync(source,destination,cancellation.Token,overwriteConfirmed:true) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: backend.ExportCurrentOffsetCsvAsync(source,destination,cancellation.Token,overwriteConfirmed:true) |
| 125 | try | 예외 처리 범위입니다: try |
| 126 | assignment | 값을 대상에 대입합니다: refused=true |
| 126 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when(cancelDuringCopy) |
| 127 | assignment | 값을 대상에 대입합니다: refused=true |
| 127 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) when(!cancelDuringCopy) |
| 128 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(destination) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(triggered&&refused&&await System.IO.File.ReadAllTextAsync(destination)=="existing user copy retained") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(destination) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Directory.GetFiles(directory,"*.tmp").Length==0&&System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(original)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.tmp") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath).SequenceEqual(original) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(saved.FilePath) |
| 130 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 133 | await | 비동기 완료를 기다립니다: await Check("offset_csv_export_without_saved_file_does_not_invent_measured_zero_csv",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var target=Path.Combine(f.Root,"empty.csv"); await Reject(()=>Expor |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_export_without_saved_file_does_not_invent_measured_zero_csv",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var target=Path.Combine(f.Root,"empty.csv"); await Reject(()=>E… |
| 135 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"empty.csv") |
| 135 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 135 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 135 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"empty.csv"); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"empty.csv") |
| 136 | await | 비동기 완료를 기다립니다: await Reject(()=>ExportCopy(f,s,target)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>ExportCopy(f,s,target)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!System.IO.File.Exists(target)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(target) |
| 138 | await | 비동기 완료를 기다립니다: await Check("offset_csv_roundtrip_import_is_absolute_sparse_and_preserves_measured_zero_vs_init",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"renamed.csv");await ExportCopy(f,s,target); var imported=awa |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_roundtrip_import_is_absolute_sparse_and_preserves_measured_zero_vs_init",async()=> { var(f,s,saved)=await Saved();var target=Path.Combine(f.Root,"renamed.csv");await ExportCopy(f,s,target); var imported… |
| 140 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 140 | await | 비동기 완료를 기다립니다: await Saved() |
| 140 | await | 비동기 완료를 기다립니다: await ExportCopy(f,s,target) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"renamed.csv") |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExportCopy(f,s,target) |
| 140 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"renamed.csv"); |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"renamed.csv") |
| 141 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,target,default) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,target,default) |
| 141 | local-declaration | 지역 변수를 선언합니다: var imported=await f.Backend.ImportOffsetBundleAsync(s,target,default); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: imported=await f.Backend.ImportOffsetBundleAsync(s,target,default) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(s,"A1") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(s,"B1") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(s,"A2") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(s,"B2") |
| 142 | local-declaration | 지역 변수를 선언합니다: var a=At(s,"A1"); |
| 142 | local-declaration | 지역 변수를 선언합니다: var zero=At(s,"B1"); |
| 142 | local-declaration | 지역 변수를 선언합니다: var init=At(s,"A2"); |
| 142 | local-declaration | 지역 변수를 선언합니다: var missing=At(s,"B2"); |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: a=At(s,"A1") |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: zero=At(s,"B1") |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: init=At(s,"A2") |
| 142 | variable-initializer | 변수의 초기값을 지정합니다: missing=At(s,"B2") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(imported[a.Key]==new ST_MANUAL_OFFSET(12,-23)&&imported[zero.Key]==ST_MANUAL_OFFSET.Zero) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(12,-23) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!f.Backend.ImportedInitializedOffsetKeys.Contains(zero.OffsetKey)&&f.Backend.ImportedInitializedOffsetKeys.Contains(init.OffsetKey)&&f.Backend.ImportedInitializedOffsetKeys.Contains(missing.OffsetKey)) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedInitializedOffsetKeys.Contains(zero.OffsetKey) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedInitializedOffsetKeys.Contains(init.OffsetKey) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedInitializedOffsetKeys.Contains(missing.OffsetKey) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(f.Backend.ImportedOffsetDescription.Contains("모델 정보 없음")&&f.Backend.ImportedOffsetDescription.Contains("모델 QA")&&f.Backend.ImportedOffsetDescription.Contains("초안")) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedOffsetDescription.Contains("모델 정보 없음") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedOffsetDescription.Contains("모델 QA") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedOffsetDescription.Contains("초안") |
| 146 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).ContentSha256==saved.ContentSha256) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 148 | await | 비동기 완료를 기다립니다: await Check("offset_csv_legacy_scanner_rows_convert_once_without_reapplying_scale_or_current_B",async()=> { var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="200"});var s=await f.Backend.LoadAsync(null,default); va |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_legacy_scanner_rows_convert_once_without_reapplying_scale_or_current_B",async()=> { var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="200"});var s=await f.Backend.LoadAsync(null,default)… |
| 150 | assignment | 값을 대상에 대입합니다: ["REVIEW_OFFSET_SCALE"]="200" |
| 150 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="200"}) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(){["REVIEW_OFFSET_SCALE"]="200"} |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 150 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="200"}); |
| 150 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture(settingOverrides:new(){["REVIEW_OFFSET_SCALE"]="200"}) |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 151 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(input,"CELLID,SHOTID,REVIEWOFFSETX,REVIEWOFFSETY,COORDINATE_SPACE\n1,A1,0.012,-0.023,SCANNER\n") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"legacy.csv") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(input,"CELLID,SHOTID,REVIEWOFFSETX,REVIEWOFFSETY,COORDINATE_SPACE\n1,A1,0.012,-0.023,SCANNER\n") |
| 151 | local-declaration | 지역 변수를 선언합니다: var input=Path.Combine(f.Root,"legacy.csv"); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: input=Path.Combine(f.Root,"legacy.csv") |
| 152 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,input,default) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,input,default) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: At(s,"A1") |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(values[a.Key]==new ST_MANUAL_OFFSET(12,23)) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(12,23) |
| 152 | local-declaration | 지역 변수를 선언합니다: var values=await f.Backend.ImportOffsetBundleAsync(s,input,default); |
| 152 | local-declaration | 지역 변수를 선언합니다: var a=At(s,"A1"); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: values=await f.Backend.ImportOffsetBundleAsync(s,input,default) |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: a=At(s,"A1") |
| 153 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).Rows.Count==0) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 155 | await | 비동기 완료를 기다립니다: await Check("offset_csv_import_rejects_named_foreign_model_and_unknown_or_changed_hidden_rows",async()=> { var(f,s,saved)=await Saved();var foreign=await f.Offsets.SaveNew("OTHER",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_import_rejects_named_foreign_model_and_unknown_or_changed_hidden_rows",async()=> { var(f,s,saved)=await Saved();var foreign=await f.Offsets.SaveNew("OTHER",[new(1,"A1",.012,-.023){IsDesignCoordinate=tru… |
| 157 | assignment | 값을 대상에 대입합니다: var(f,s,saved)=await Saved() |
| 157 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 157 | await | 비동기 완료를 기다립니다: await Saved() |
| 157 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("OTHER",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("OTHER",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 157 | local-declaration | 지역 변수를 선언합니다: var foreign=await f.Offsets.SaveNew("OTHER",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: foreign=await f.Offsets.SaveNew("OTHER",[new(1,"A1",.012,-.023){IsDesignCoordinate=true}]) |
| 158 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ImportOffsetBundleAsync(s,foreign.FilePath,default)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ImportOffsetBundleAsync(s,foreign.FilePath,default)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,foreign.FilePath,default) |
| 159 | foreach | 컬렉션 요소를 순회합니다: foreach (var tail in new[]{"100,Z99,0.001,0.002,DESIGN,MEASURED,","99,Z99,0.999,-0.345678,SCANNER,MEASURED,"}) |
| 161 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(target,"CELLID,SHOTID,REVIEWOFFSETX,REVIEWOFFSETY,COORDINATE_SPACE,MEASUREMENT_STATE,MEASUREMENT_INITIALIZED_AT\n1,A1,0.012,-0.023,DESIGN,MEASURED,\n"+tail+"\n") |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"foreign.csv") |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(target,"CELLID,SHOTID,REVIEWOFFSETX,REVIEWOFFSETY,COORDINATE_SPACE,MEASUREMENT_STATE,MEASUREMENT_INITIALIZED_AT\n1,A1,0.012,-0.023,DESIGN,MEASURED,\n"+tail+"\n") |
| 161 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"foreign.csv"); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"foreign.csv") |
| 162 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ImportOffsetBundleAsync(s,target,default)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ImportOffsetBundleAsync(s,target,default)) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,target,default) |
| 164 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).ContentSha256==saved.ContentSha256) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 166 | await | 비동기 완료를 기다립니다: await Check("offset_csv_import_rejects_invalid_header_duplicates_nan_space_and_init_nonzero",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var target=Path.Combine(f.Root,"bad.csv"); foreach(var text |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_import_rejects_invalid_header_duplicates_nan_space_and_init_nonzero",async()=> { var f=new Fixture();var s=await f.Backend.LoadAsync(null,default);var target=Path.Combine(f.Root,"bad.csv"); foreach(var … |
| 168 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"bad.csv") |
| 168 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 168 | local-declaration | 지역 변수를 선언합니다: var s=await f.Backend.LoadAsync(null,default); |
| 168 | local-declaration | 지역 변수를 선언합니다: var target=Path.Combine(f.Root,"bad.csv"); |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: s=await f.Backend.LoadAsync(null,default) |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: target=Path.Combine(f.Root,"bad.csv") |
| 169 | foreach | 컬렉션 요소를 순회합니다: foreach (var text in new[]{"wrong,header\n1,2\n", "CELLID,SHOTID,REVIEWOFFSETX,REVIEWOFFSETY\n1,A1,0,0\n1,A1,1,2\n", "CELLID,SHOTID,REVIEWOFFSETX,REVIEWOFFSETY\n1,A1,0,0\n1,A-1,1,2\n", "CELLID,SHOTID,REVIEWOFFSETX,REVIEWOFFSETY\n1 |
| 175 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(target,text) |
| 175 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ImportOffsetBundleAsync(s,target,default)) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(target,text) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ImportOffsetBundleAsync(s,target,default)) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,target,default) |
| 177 | await | 비동기 완료를 기다립니다: await Check("offset_csv_reader_wrapper_matches_actual_latest_reader_without_publishing_or_reformatting",async()=> { var(f,_,saved)=await Saved();var actual=await f.Offsets.LoadLatest("QA");var raw=CReviewOffsetFile.ReadSnapshotFil |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_reader_wrapper_matches_actual_latest_reader_without_publishing_or_reformatting",async()=> { var(f,_,saved)=await Saved();var actual=await f.Offsets.LoadLatest("QA");var raw=CReviewOffsetFile.ReadSnapsho… |
| 179 | assignment | 값을 대상에 대입합니다: var(f,_,saved)=await Saved() |
| 179 | await | 비동기 완료를 기다립니다: await Saved() |
| 179 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetFile.ReadSnapshotFile("QA",saved.FilePath) |
| 179 | local-declaration | 지역 변수를 선언합니다: var actual=await f.Offsets.LoadLatest("QA"); |
| 179 | local-declaration | 지역 변수를 선언합니다: var raw=CReviewOffsetFile.ReadSnapshotFile("QA",saved.FilePath); |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: actual=await f.Offsets.LoadLatest("QA") |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: raw=CReviewOffsetFile.ReadSnapshotFile("QA",saved.FilePath) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(raw.ContentSha256==actual.ContentSha256&&raw.Rows.SequenceEqual(actual.Rows)&&raw.HasMeasurementStateMetadata==actual.HasMeasurementStateMetadata) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: raw.Rows.SequenceEqual(actual.Rows) |
| 181 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).FilePath==saved.FilePath) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 183 | await | 비동기 완료를 기다립니다: await Check("offset_csv_json_bundle_import_remains_compatible_and_validates_original_identity",async()=> { var(f,s,_)=await Saved();var path=Path.Combine(f.Root,"old compatible.json");await f.Backend.ExportOffsetBundleAsync(s,s.Va |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_csv_json_bundle_import_remains_compatible_and_validates_original_identity",async()=> { var(f,s,_)=await Saved();var path=Path.Combine(f.Root,"old compatible.json");await f.Backend.ExportOffsetBundleAsync(s,… |
| 185 | assignment | 값을 대상에 대입합니다: var(f,s,_)=await Saved() |
| 185 | await | 비동기 완료를 기다립니다: await Saved() |
| 185 | await | 비동기 완료를 기다립니다: await f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Saved() |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"old compatible.json") |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportOffsetBundleAsync(s,s.Values,path,false,false,default) |
| 185 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Root,"old compatible.json"); |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Root,"old compatible.json") |
| 186 | await | 비동기 완료를 기다립니다: await f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportOffsetBundleAsync(s,path,default) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(imported.All(pair=>pair.Value==s.Values[pair.Key])&&f.Backend.ImportedOffsetDescription.Contains("JSON")) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: imported.All(pair=>pair.Value==s.Values[pair.Key]) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ImportedOffsetDescription.Contains("JSON") |
| 186 | local-declaration | 지역 변수를 선언합니다: var imported=await f.Backend.ImportOffsetBundleAsync(s,path,default); |
| 186 | variable-initializer | 변수의 초기값을 지정합니다: imported=await f.Backend.ImportOffsetBundleAsync(s,path,default) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunOffsetCsvTransferChecks"]
 N0["L49 foreach"]
 M -->|포함| N0
 N1["L74 using"]
 M -->|포함| N1
 N2["L75 catch"]
 N1 -->|포함| N2
 N3["L75 try"]
 N1 -->|포함| N3
 N4["L82 foreach"]
 M -->|포함| N4
 N5["L92 foreach"]
 M -->|포함| N5
 N6["L100 catch"]
 M -->|포함| N6
 N7["L100 try"]
 M -->|포함| N7
 N8["L106 foreach"]
 M -->|포함| N8
 N9["L125 try"]
 N8 -->|포함| N9
 N10["L126 catch"]
 N9 -->|포함| N10
 N11["L127 catch"]
 N9 -->|포함| N11
 N12["L159 foreach"]
 M -->|포함| N12
 N13["L169 foreach"]
 M -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Saved` · L14–22

[tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:14–22](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L14-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource Source, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Saved)> Saved() |
| 접근/수식자 | Private / static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Program.Fixture F, Drilling.UI.Menu.Menus.CManualInspectionSource Source, Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA Saved)> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 17 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 16 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 16 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",[ new(1,"A1",.012,-.023){IsDesignCoordinate=true}, new(1,"B1",0,0){IsDesignCoordinate=true}, new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}, new(99,"Z99",.234567,-.345678) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",[ new(1,"A1",.012,-.023){IsDesignCoordinate=true}, new(1,"B1",0,0){IsDesignCoordinate=true}, new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}, new(99,"Z99",.234567,-.345… |
| 16 | local-declaration | 지역 변수를 선언합니다: var saved=await f.Offsets.SaveNew("QA",[ new(1,"A1",.012,-.023){IsDesignCoordinate=true}, new(1,"B1",0,0){IsDesignCoordinate=true}, new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}, new(99,"Z99",.234567 |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: saved=await f.Offsets.SaveNew("QA",[ new(1,"A1",.012,-.023){IsDesignCoordinate=true}, new(1,"B1",0,0){IsDesignCoordinate=true}, new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true}, new(99,"Z99",.234567,-.3 |
| 17 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.012,-.023){IsDesignCoordinate=true} |
| 18 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"B1",0,0){IsDesignCoordinate=true} |
| 19 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 19 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A2",0,0){IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true} |
| 20 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=false |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,"Z99",.234567,-.345678){IsDesignCoordinate=false} |
| 21 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 21 | return | 호출자에게 값 또는 제어를 반환합니다: return (f,await f.Backend.LoadAsync(null,default),saved); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `ExportCopy` · L23–24

[tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:23–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L23-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task ExportCopy(Program.Fixture, Drilling.UI.Menu.Menus.CManualInspectionSource, string, bool) |
| 접근/수식자 | Private / static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| f | Program.Fixture | None | False /  |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| target | string | None | False /  |
| overwrite | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | f.Backend.ExportCurrentOffsetCsvAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | assignment | 값을 대상에 대입합니다: _=await f.Backend.ExportCurrentOffsetCsvAsync(source,target,default,overwrite) |
| 24 | await | 비동기 완료를 기다립니다: await f.Backend.ExportCurrentOffsetCsvAsync(source,target,default,overwrite) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExportCurrentOffsetCsvAsync(source,target,default,overwrite) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `At` · L25–26

[tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:25–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L25-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT At(Drilling.UI.Menu.Menus.CManualInspectionSource, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:243:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| shot | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | source.Points.First | candidate | OverloadResolutionFailure |
| 26 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p=>CReviewShotNameFormatter.ToMatrixName(p.ShotNo,2)==shot) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Selected` · L111–121

[tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:111–121](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs#L111-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Selected() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs:243:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | Directory.GetFiles | resolved | string[] System.IO.Directory.GetFiles(string, string) |
| 118 | cancellation.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.GetFiles(directory,"*.tmp") |
| 115 | if | 조건에 따라 분기합니다: if (!triggered && Directory.GetFiles(directory,"*.tmp").Length>0) |
| 117 | assignment | 값을 대상에 대입합니다: triggered=true |
| 118 | assignment | 값을 대상에 대입합니다: f.Selected="OTHER" |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Cancel() |
| 118 | else | 앞 조건이 거짓인 경로입니다: else |
| 118 | if | 조건에 따라 분기합니다: if (cancelDuringCopy) |
| 120 | return | 호출자에게 값 또는 제어를 반환합니다: return f.Selected; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Selected"]
 N0["L115 if"]
 M -->|포함| N0
 N1["L118 else"]
 N0 -->|포함| N1
 N2["L118 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/OffsetCsvTransferCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
