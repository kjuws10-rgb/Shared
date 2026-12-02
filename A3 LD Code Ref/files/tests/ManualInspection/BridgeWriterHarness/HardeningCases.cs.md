# tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | f8609bf60eee4986e9b1128e15a705ff8dca8213160d74333f324310669078df |
| 파일 분류 | code |
| 원본 크기/행 | 10,740 bytes / 140 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/7bda6621ae227d2a6b47.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–140 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunHardeningCases | MethodDeclaration | L8–137 | System.Threading.Tasks.Task Program.RunHardeningCases() |
| Write | LocalFunctionStatement | L34–34 | System.Threading.Tasks.Task<bool> Write(Drilling.File.ReviewOffset.CReviewOffsetFile, string, int) |
| Hash | MethodDeclaration | L139–139 | string Program.Hash(string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunHardeningCases` · L8–137

[tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:8–137](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L8-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunHardeningCases() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:132:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | CheckAsync | candidate | OverloadResolutionFailure |
| 12 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 12 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 13 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 14 | True | candidate | OverloadResolutionFailure |
| 14 | Hash | candidate | OverloadResolutionFailure |
| 15 | Near | candidate | OverloadResolutionFailure |
| 16 | f.Store.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 16 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | Hash | candidate | OverloadResolutionFailure |
| 18 | Near | candidate | OverloadResolutionFailure |
| 20 | CheckAsync | candidate | OverloadResolutionFailure |
| 22 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 22 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Hash | candidate | OverloadResolutionFailure |
| 23 | File.ReadAllText | unresolved | None |
| 23 | File.GetLastWriteTimeUtc | unresolved | None |
| 24 | File.WriteAllText | unresolved | None |
| 24 | text.Replace | unresolved | None |
| 24 | new System.Text.UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |
| 24 | File.SetLastWriteTimeUtc | unresolved | None |
| 25 | ThrowsAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 25 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | ActiveCount | candidate | OverloadResolutionFailure |
| 26 | Near | candidate | OverloadResolutionFailure |
| 26 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 28 | CheckAsync | candidate | OverloadResolutionFailure |
| 30 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 30 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | new ManualResetEventSlim | resolved | System.Threading.ManualResetEventSlim.ManualResetEventSlim() |
| 31 | new ManualResetEventSlim | resolved | System.Threading.ManualResetEventSlim.ManualResetEventSlim() |
| 32 | new CReviewOffsetFile | candidate | OverloadResolutionFailure |
| 32 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 32 | entered.Set | resolved | void System.Threading.ManualResetEventSlim.Set() |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | release.Wait | resolved | bool System.Threading.ManualResetEventSlim.Wait(System.TimeSpan) |
| 32 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 33 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66 |
| 33 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 35 | Task.Run | resolved | System.Threading.Tasks.Task<bool> System.Threading.Tasks.Task.Run<bool>(System.Func<System.Threading.Tasks.Task<bool>?>) |
| 35 | Write | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | entered.Wait | resolved | bool System.Threading.ManualResetEventSlim.Wait(System.TimeSpan) |
| 36 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 37 | Task.Run | resolved | System.Threading.Tasks.Task<bool> System.Threading.Tasks.Task.Run<bool>(System.Func<System.Threading.Tasks.Task<bool>?>) |
| 37 | Write | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 38 | release.Set | resolved | void System.Threading.ManualResetEventSlim.Set() |
| 39 | Task.WhenAll | resolved | System.Threading.Tasks.Task<bool[]> System.Threading.Tasks.Task.WhenAll<bool>(params System.ReadOnlySpan<System.Threading.Tasks.Task<bool>>) |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | result.Count | resolved | int System.Collections.Generic.IEnumerable<bool>.Count<bool>(System.Func<bool, bool>) |
| 39 | ActiveCount | candidate | OverloadResolutionFailure |
| 41 | CheckAsync | candidate | OverloadResolutionFailure |
| 43 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 44 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66 |
| 44 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 45 | peer.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 45 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 47 | ThrowsAsync | candidate | OverloadResolutionFailure |
| 47 | f.Store.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 47 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | ActiveCount | candidate | OverloadResolutionFailure |
| 49 | CheckAsync | candidate | OverloadResolutionFailure |
| 51 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | f.Store.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 52 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 55 | File.GetLastWriteTimeUtc | unresolved | None |
| 55 | new FileInfo | candidate | OverloadResolutionFailure |
| 56 | File.WriteAllText | unresolved | None |
| 56 | File.ReadAllText(history).Replace | unresolved | None |
| 56 | File.ReadAllText | unresolved | None |
| 56 | new System.Text.UTF8Encoding | resolved | System.Text.UTF8Encoding.UTF8Encoding(bool) |
| 56 | File.SetLastWriteTimeUtc | unresolved | None |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | new FileInfo | candidate | OverloadResolutionFailure |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 58 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 60 | CheckAsync | candidate | OverloadResolutionFailure |
| 62 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66 |
| 62 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 62 | FixedTime.AddDays | resolved | System.DateTimeOffset System.DateTimeOffset.AddDays(double) |
| 63 | future.SaveNew | candidate | OverloadResolutionFailure |
| 63 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 64 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | Near | candidate | OverloadResolutionFailure |
| 67 | CheckAsync | candidate | OverloadResolutionFailure |
| 69 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 69 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66 |
| 70 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 70 | first.SavedAt.AddTicks | unresolved | None |
| 71 | peer.SaveNew | candidate | OverloadResolutionFailure |
| 71 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | True | candidate | OverloadResolutionFailure |
| 71 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 73 | CheckAsync | candidate | OverloadResolutionFailure |
| 75 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 75 | new DateTimeOffset | resolved | System.DateTimeOffset.DateTimeOffset(int, int, int, int, int, int, int, System.TimeSpan) |
| 76 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66 |
| 76 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 77 | store.SaveNew | candidate | OverloadResolutionFailure |
| 77 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | store.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 78 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 80 | store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 80 | True | candidate | OverloadResolutionFailure |
| 81 | store.RollbackLatest | candidate | OverloadResolutionFailure |
| 82 | True | candidate | OverloadResolutionFailure |
| 82 | store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 83 | True | candidate | OverloadResolutionFailure |
| 83 | store.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 84 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66 |
| 84 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 85 | True | candidate | OverloadResolutionFailure |
| 85 | fresh.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 87 | CheckAsync | candidate | OverloadResolutionFailure |
| 89 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | f.Store.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 90 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | f.Store.RollbackLatest | candidate | OverloadResolutionFailure |
| 92 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:66 |
| 92 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 93 | True | candidate | OverloadResolutionFailure |
| 93 | fresh.FindSourceApplication | candidate | OverloadResolutionFailure |
| 94 | fresh.FindCommittedSourceApplication | candidate | OverloadResolutionFailure |
| 95 | True | candidate | OverloadResolutionFailure |
| 95 | File.Exists | unresolved | None |
| 97 | CheckAsync | candidate | OverloadResolutionFailure |
| 99 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 99 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | File.Copy | unresolved | None |
| 100 | Path.Combine | candidate | OverloadResolutionFailure |
| 100 | Path.GetDirectoryName | candidate | OverloadResolutionFailure |
| 101 | ThrowsAsync | candidate | OverloadResolutionFailure |
| 101 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 101 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | True | candidate | OverloadResolutionFailure |
| 101 | ActiveCount | candidate | OverloadResolutionFailure |
| 103 | CheckAsync | candidate | OverloadResolutionFailure |
| 105 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 105 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | f.Store.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 106 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 108 | File.ReadAllBytes | unresolved | None |
| 109 | new FileStream | candidate | OverloadResolutionFailure |
| 110 | ThrowsAsync | candidate | OverloadResolutionFailure |
| 110 | f.Store.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 110 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | True | candidate | OverloadResolutionFailure |
| 111 | File.ReadAllBytes(history).SequenceEqual | unresolved | None |
| 111 | File.ReadAllBytes | unresolved | None |
| 112 | True | candidate | OverloadResolutionFailure |
| 112 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 112 | ActiveCount | candidate | OverloadResolutionFailure |
| 113 | True | candidate | OverloadResolutionFailure |
| 113 | Directory.EnumerateFiles(Path.GetDirectoryName(first.FilePath)!, "*.tmp", SearchOption.AllDirectories).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 113 | Directory.EnumerateFiles | candidate | OverloadResolutionFailure |
| 113 | Path.GetDirectoryName | candidate | OverloadResolutionFailure |
| 115 | CheckAsync | candidate | OverloadResolutionFailure |
| 117 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 118 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare, int, System.IO.FileOptions) |
| 120 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource(int) |
| 121 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 122 | True | candidate | OverloadResolutionFailure |
| 124 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 124 | True | candidate | OverloadResolutionFailure |
| 124 | File.Exists | unresolved | None |
| 126 | CheckAsync | candidate | OverloadResolutionFailure |
| 128 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 128 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 129 | new ProcessStartInfo | resolved | System.Diagnostics.ProcessStartInfo.ProcessStartInfo(string) |
| 130 | info.ArgumentList.Add | resolved | void System.Collections.ObjectModel.Collection<string>.Add(string) |
| 130 | info.ArgumentList.Add | resolved | void System.Collections.ObjectModel.Collection<string>.Add(string) |
| 130 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 130 | info.ArgumentList.Add | resolved | void System.Collections.ObjectModel.Collection<string>.Add(string) |
| 131 | new FileStream | resolved | System.IO.FileStream.FileStream(string, System.IO.FileMode, System.IO.FileAccess, System.IO.FileShare, int, System.IO.FileOptions) |
| 132 | Process.Start | resolved | System.Diagnostics.Process? System.Diagnostics.Process.Start(System.Diagnostics.ProcessStartInfo) |
| 133 | File.Exists | unresolved | None |
| 133 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 134 | True | candidate | OverloadResolutionFailure |
| 134 | File.Exists | unresolved | None |
| 134 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int) |
| 134 | True | candidate | OverloadResolutionFailure |
| 134 | File.Exists | unresolved | None |
| 135 | held.Dispose | resolved | void System.IO.Stream.Dispose() |
| 135 | peer.WaitForExitAsync().WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |
| 135 | peer.WaitForExitAsync | resolved | System.Threading.Tasks.Task System.Diagnostics.Process.WaitForExitAsync(System.Threading.CancellationToken) |
| 135 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 135 | True | candidate | OverloadResolutionFailure |
| 135 | File.Exists | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | await | 비동기 완료를 기다립니다: await CheckAsync("load_and_all_save_paths_return_actual_file_sha_and_precision", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(1.234567, -2.345678)); var b = await f.Store.LoadLatest("QA"); True(a.Conte |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("load_and_all_save_paths_return_actual_file_sha_and_precision", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(1.234567, -2.345678)); var b = await f.Store.LoadLatest("QA"); True(a.C… |
| 12 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(1.234567, -2.345678)) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(1.234567, -2.345678)) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1.234567, -2.345678) |
| 12 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 12 | local-declaration | 지역 변수를 선언합니다: var a = await f.Store.SaveNew("QA", Rows(1.234567, -2.345678)); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: a = await f.Store.SaveNew("QA", Rows(1.234567, -2.345678)) |
| 13 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 13 | local-declaration | 지역 변수를 선언합니다: var b = await f.Store.LoadLatest("QA"); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: b = await f.Store.LoadLatest("QA") |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.ContentSha256 == Hash(a.FilePath) && b.ContentSha256 == a.ContentSha256) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hash(a.FilePath) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(a.Rows[0].ReviewOffsetX, b.Rows[0].ReviewOffsetX, 1e-12) |
| 16 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewFromSource("QA", Rows(2.456789, -.123456), Source(f.Root, "precision"), false) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewFromSource("QA", Rows(2.456789, -.123456), Source(f.Root, "precision"), false) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2.456789, -.123456) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "precision") |
| 16 | local-declaration | 지역 변수를 선언합니다: var c = await f.Store.SaveNewFromSource("QA", Rows(2.456789, -.123456), Source(f.Root, "precision"), false); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: c = await f.Store.SaveNewFromSource("QA", Rows(2.456789, -.123456), Source(f.Root, "precision"), false) |
| 17 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 17 | local-declaration | 지역 변수를 선언합니다: var d = await f.Store.LoadLatest("QA"); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: d = await f.Store.LoadLatest("QA") |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.ContentSha256 == Hash(c.FilePath)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hash(c.FilePath) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(c.Rows[0].ReviewOffsetX, d.Rows[0].ReviewOffsetX, 1e-12) |
| 20 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_same_path_replacement_rejects_stale_content_hash", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(1, 1)); var original = Hash(a.FilePath); var text = File.ReadAllText(a.FilePath); v |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_same_path_replacement_rejects_stale_content_hash", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(1, 1)); var original = Hash(a.FilePath); var text = File.ReadAllText(a.FilePath… |
| 22 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(1, 1)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(1, 1)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hash(a.FilePath) |
| 22 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 22 | local-declaration | 지역 변수를 선언합니다: var a = await f.Store.SaveNew("QA", Rows(1, 1)); |
| 22 | local-declaration | 지역 변수를 선언합니다: var original = Hash(a.FilePath); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: a = await f.Store.SaveNew("QA", Rows(1, 1)) |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: original = Hash(a.FilePath) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(a.FilePath) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.GetLastWriteTimeUtc(a.FilePath) |
| 23 | local-declaration | 지역 변수를 선언합니다: var text = File.ReadAllText(a.FilePath); |
| 23 | local-declaration | 지역 변수를 선언합니다: var time = File.GetLastWriteTimeUtc(a.FilePath); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: text = File.ReadAllText(a.FilePath) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: time = File.GetLastWriteTimeUtc(a.FilePath) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(a.FilePath, text.Replace("0.001000", "0.009000"), new System.Text.UTF8Encoding(true)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Replace("0.001000", "0.009000") |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new System.Text.UTF8Encoding(true) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.SetLastWriteTimeUtc(a.FilePath, time) |
| 25 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", a.FilePath, Rows(2, 2), Source(f.Root, "same-path"), expectedLatestContentSha256: original)) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", a.FilePath, Rows(2, 2), Source(f.Root, "same-path"), expectedLatestContentSha256: original)) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", a.FilePath, Rows(2, 2), Source(f.Root, "same-path"), expectedLatestContentSha256: original) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "same-path") |
| 26 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ActiveCount(a) == 1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(a) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near((await f.Store.LoadLatest("QA")).Rows[0].ReviewOffsetX, .009) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 28 | await | 비동기 완료를 기다립니다: await CheckAsync("shared_store_instances_allow_only_one_compare_and_save", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(0, 0)); using var entered = new ManualResetEventSlim(); using var release = new M |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("shared_store_instances_allow_only_one_compare_and_save", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(0, 0)); using var entered = new ManualResetEventSlim(); using var release = n… |
| 30 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(0, 0)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(0, 0)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(0, 0) |
| 30 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 30 | local-declaration | 지역 변수를 선언합니다: var a = await f.Store.SaveNew("QA", Rows(0, 0)); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: a = await f.Store.SaveNew("QA", Rows(0, 0)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ManualResetEventSlim() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ManualResetEventSlim() |
| 31 | using-declaration | 정리할 자원을 선언합니다: using var entered = new ManualResetEventSlim(); |
| 31 | using-declaration | 정리할 자원을 선언합니다: using var release = new ManualResetEventSlim(); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: entered = new ManualResetEventSlim() |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: release = new ManualResetEventSlim() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => { entered.Set(); True(release.Wait(TimeSpan.FromSeconds(5))); return FixedTime; }) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Set() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(release.Wait(TimeSpan.FromSeconds(5))) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Wait(TimeSpan.FromSeconds(5)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 32 | local-declaration | 지역 변수를 선언합니다: var slow = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => { entered.Set(); True(release.Wait(TimeSpan.FromSeconds(5))); return FixedTime; }); |
| 32 | return | 호출자에게 값 또는 제어를 반환합니다: return FixedTime; |
| 32 | variable-initializer | 변수의 초기값을 지정합니다: slow = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => { entered.Set(); True(release.Wait(TimeSpan.FromSeconds(5))); return FixedTime; }) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 33 | local-declaration | 지역 변수를 선언합니다: var peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Write(slow, Source(f.Root, "shared-slow"), 1)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Write(slow, Source(f.Root, "shared-slow"), 1) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "shared-slow") |
| 35 | local-declaration | 지역 변수를 선언합니다: var first = Task.Run(() => Write(slow, Source(f.Root, "shared-slow"), 1)); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: first = Task.Run(() => Write(slow, Source(f.Root, "shared-slow"), 1)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(entered.Wait(TimeSpan.FromSeconds(3))) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: entered.Wait(TimeSpan.FromSeconds(3)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(3) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Write(peer, Source(f.Root, "shared-peer"), 2)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Write(peer, Source(f.Root, "shared-peer"), 2) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "shared-peer") |
| 37 | local-declaration | 지역 변수를 선언합니다: var second = Task.Run(() => Write(peer, Source(f.Root, "shared-peer"), 2)); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: second = Task.Run(() => Write(peer, Source(f.Root, "shared-peer"), 2)) |
| 38 | await | 비동기 완료를 기다립니다: await Task.Delay(100) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(100) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: release.Set() |
| 39 | await | 비동기 완료를 기다립니다: await Task.WhenAll(first, second) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(first, second) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.Count(p => p) == 1 && ActiveCount(a) == 2) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.Count(p => p) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(a) |
| 39 | local-declaration | 지역 변수를 선언합니다: var result = await Task.WhenAll(first, second); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: result = await Task.WhenAll(first, second) |
| 41 | await | 비동기 완료를 기다립니다: await CheckAsync("warm_history_cache_observes_other_store_commit", async () => { var f = Fixture(); var source = Source(f.Root, "warm"); True(await f.Store.FindSourceApplication("QA", source) is null); var peer = new CReviewOffset |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("warm_history_cache_observes_other_store_commit", async () => { var f = Fixture(); var source = Source(f.Root, "warm"); True(await f.Store.FindSourceApplication("QA", source) is null); var peer = new CReviewOf… |
| 43 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", source) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "warm") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await f.Store.FindSourceApplication("QA", source) is null) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", source) |
| 43 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 43 | local-declaration | 지역 변수를 선언합니다: var source = Source(f.Root, "warm"); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: source = Source(f.Root, "warm") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 44 | local-declaration | 지역 변수를 선언합니다: var peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime) |
| 45 | await | 비동기 완료를 기다립니다: await peer.SaveNewFromSource("QA", Rows(1, 1), source, false) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: peer.SaveNewFromSource("QA", Rows(1, 1), source, false) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 45 | local-declaration | 지역 변수를 선언합니다: var saved = await peer.SaveNewFromSource("QA", Rows(1, 1), source, false); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: saved = await peer.SaveNewFromSource("QA", Rows(1, 1), source, false) |
| 46 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", source) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await f.Store.FindSourceApplication("QA", source) is not null) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", source) |
| 47 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewFromSource("QA", Rows(2, 2), source, false)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewFromSource("QA", Rows(2, 2), source, false)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewFromSource("QA", Rows(2, 2), source, false) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ActiveCount(saved) == 1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(saved) |
| 49 | await | 비동기 완료를 기다립니다: await CheckAsync("history_same_length_and_time_replacement_invalidates_digest_cache", async () => { var f = Fixture(); var a = Source(f.Root, "sameA"); var b = Source(f.Root, "sameB"); await f.Store.SaveNewFromSource("QA", Rows(1, |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("history_same_length_and_time_replacement_invalidates_digest_cache", async () => { var f = Fixture(); var a = Source(f.Root, "sameA"); var b = Source(f.Root, "sameB"); await f.Store.SaveNewFromSource("QA", Row… |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "sameA") |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "sameB") |
| 51 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 51 | local-declaration | 지역 변수를 선언합니다: var a = Source(f.Root, "sameA"); |
| 51 | local-declaration | 지역 변수를 선언합니다: var b = Source(f.Root, "sameB"); |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: a = Source(f.Root, "sameA") |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: b = Source(f.Root, "sameB") |
| 52 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewFromSource("QA", Rows(1, 1), a, false) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewFromSource("QA", Rows(1, 1), a, false) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 53 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", a) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", a) |
| 53 | local-declaration | 지역 변수를 선언합니다: var history = (await f.Store.FindSourceApplication("QA", a))!.HistoryFilePath; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: history = (await f.Store.FindSourceApplication("QA", a))!.HistoryFilePath |
| 54 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", b) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await f.Store.FindSourceApplication("QA", b) is null) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", b) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.GetLastWriteTimeUtc(history) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(history) |
| 55 | local-declaration | 지역 변수를 선언합니다: var time = File.GetLastWriteTimeUtc(history); |
| 55 | local-declaration | 지역 변수를 선언합니다: var length = new FileInfo(history).Length; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: time = File.GetLastWriteTimeUtc(history) |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: length = new FileInfo(history).Length |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(history, File.ReadAllText(history).Replace("sameA.csv", "sameB.csv"), new System.Text.UTF8Encoding(true)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(history).Replace("sameA.csv", "sameB.csv") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(history) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new System.Text.UTF8Encoding(true) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.SetLastWriteTimeUtc(history, time) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(new FileInfo(history).Length == length) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileInfo(history) |
| 58 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", b) |
| 58 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", a) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await f.Store.FindSourceApplication("QA", b) is not null && await f.Store.FindSourceApplication("QA", a) is null) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", b) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", a) |
| 60 | await | 비동기 완료를 기다립니다: await CheckAsync("backward_clock_save_is_the_new_active_revision", async () => { var f = Fixture(); var future = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(2)); var old = await future.SaveNew("QA |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("backward_clock_save_is_the_new_active_revision", async () => { var f = Fixture(); var future = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(2)); var old = await future.SaveNew… |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(2)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FixedTime.AddDays(2) |
| 62 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 62 | local-declaration | 지역 변수를 선언합니다: var future = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(2)); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: future = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(2)) |
| 63 | await | 비동기 완료를 기다립니다: await future.SaveNew("QA", Rows(1, 1)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: future.SaveNew("QA", Rows(1, 1)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 63 | local-declaration | 지역 변수를 선언합니다: var old = await future.SaveNew("QA", Rows(1, 1)); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: old = await future.SaveNew("QA", Rows(1, 1)) |
| 64 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(2, 2)) |
| 64 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(2, 2)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 64 | local-declaration | 지역 변수를 선언합니다: var saved = await f.Store.SaveNew("QA", Rows(2, 2)); |
| 64 | local-declaration | 지역 변수를 선언합니다: var actual = await f.Store.LoadLatest("QA"); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: saved = await f.Store.SaveNew("QA", Rows(2, 2)) |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: actual = await f.Store.LoadLatest("QA") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.FilePath == saved.FilePath && saved.SavedAt > old.SavedAt) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.Rows[0].ReviewOffsetX, .002) |
| 67 | await | 비동기 완료를 기다립니다: await CheckAsync("submillisecond_clock_collision_advances_version", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(1, 1)); var peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => first |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("submillisecond_clock_collision_advances_version", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(1, 1)); var peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => f… |
| 69 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(1, 1)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(1, 1)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 69 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 69 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNew("QA", Rows(1, 1)); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNew("QA", Rows(1, 1)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => first.SavedAt.AddTicks(1)) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: first.SavedAt.AddTicks(1) |
| 70 | local-declaration | 지역 변수를 선언합니다: var peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => first.SavedAt.AddTicks(1)); |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: peer = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => first.SavedAt.AddTicks(1)) |
| 71 | await | 비동기 완료를 기다립니다: await peer.SaveNew("QA", Rows(2, 2)) |
| 71 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: peer.SaveNew("QA", Rows(2, 2)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Store.LoadLatest("QA")).FilePath == second.FilePath) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 71 | local-declaration | 지역 변수를 선언합니다: var second = await peer.SaveNew("QA", Rows(2, 2)); |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: second = await peer.SaveNew("QA", Rows(2, 2)) |
| 73 | await | 비동기 완료를 기다립니다: await CheckAsync("midnight_version_shift_keeps_history_and_rollback_evidence", async () => { var f = Fixture(); var at = new DateTimeOffset(2026, 11, 20, 23, 59, 59, 999, DateTimeOffset.Now.Offset); var store = new CReviewOffsetFi |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("midnight_version_shift_keeps_history_and_rollback_evidence", async () => { var f = Fixture(); var at = new DateTimeOffset(2026, 11, 20, 23, 59, 59, 999, DateTimeOffset.Now.Offset); var store = new CReviewOffs… |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DateTimeOffset(2026, 11, 20, 23, 59, 59, 999, DateTimeOffset.Now.Offset) |
| 75 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 75 | local-declaration | 지역 변수를 선언합니다: var at = new DateTimeOffset(2026, 11, 20, 23, 59, 59, 999, DateTimeOffset.Now.Offset); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: at = new DateTimeOffset(2026, 11, 20, 23, 59, 59, 999, DateTimeOffset.Now.Offset) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => at) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 76 | local-declaration | 지역 변수를 선언합니다: var store = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => at); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: store = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => at) |
| 77 | await | 비동기 완료를 기다립니다: await store.SaveNew("QA", Rows(1, 1)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveNew("QA", Rows(1, 1)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "midnight") |
| 77 | local-declaration | 지역 변수를 선언합니다: var first = await store.SaveNew("QA", Rows(1, 1)); |
| 77 | local-declaration | 지역 변수를 선언합니다: var source = Source(f.Root, "midnight"); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: first = await store.SaveNew("QA", Rows(1, 1)) |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: source = Source(f.Root, "midnight") |
| 78 | await | 비동기 완료를 기다립니다: await store.SaveNewFromSource("QA", Rows(2, 2), source, false) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveNewFromSource("QA", Rows(2, 2), source, false) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 78 | local-declaration | 지역 변수를 선언합니다: var second = await store.SaveNewFromSource("QA", Rows(2, 2), source, false); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: second = await store.SaveNewFromSource("QA", Rows(2, 2), source, false) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(second.SavedAt.Date > first.SavedAt.Date) |
| 80 | await | 비동기 완료를 기다립니다: await store.FindSourceApplication("QA", source) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.FindSourceApplication("QA", source) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(app.AppliedAt == second.SavedAt) |
| 80 | local-declaration | 지역 변수를 선언합니다: var app = (await store.FindSourceApplication("QA", source))!; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: app = (await store.FindSourceApplication("QA", source))! |
| 81 | await | 비동기 완료를 기다립니다: await store.RollbackLatest("QA", second.FilePath) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.RollbackLatest("QA", second.FilePath) |
| 82 | await | 비동기 완료를 기다립니다: await store.FindSourceApplication("QA", source) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await store.FindSourceApplication("QA", source) is null) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.FindSourceApplication("QA", source) |
| 83 | await | 비동기 완료를 기다립니다: await store.FindCommittedSourceApplication("QA", source) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await store.FindCommittedSourceApplication("QA", source) is not null) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.FindCommittedSourceApplication("QA", source) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config")) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 84 | local-declaration | 지역 변수를 선언합니다: var fresh = new CReviewOffsetFile(Path.Combine(f.Root, "Config")); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: fresh = new CReviewOffsetFile(Path.Combine(f.Root, "Config")) |
| 85 | await | 비동기 완료를 기다립니다: await fresh.FindCommittedSourceApplication("QA", source) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await fresh.FindCommittedSourceApplication("QA", source) is not null) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.FindCommittedSourceApplication("QA", source) |
| 87 | await | 비동기 완료를 기다립니다: await CheckAsync("legacy_rollback_preserves_immutable_source_receipt_for_fresh_store", async () => { var f = Fixture(); var source = Source(f.Root, "commit-proof"); var saved = await f.Store.SaveNewFromSource("QA", Rows(1, 1), sou |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("legacy_rollback_preserves_immutable_source_receipt_for_fresh_store", async () => { var f = Fixture(); var source = Source(f.Root, "commit-proof"); var saved = await f.Store.SaveNewFromSource("QA", Rows(1, 1),… |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "commit-proof") |
| 89 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 89 | local-declaration | 지역 변수를 선언합니다: var source = Source(f.Root, "commit-proof"); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: source = Source(f.Root, "commit-proof") |
| 90 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewFromSource("QA", Rows(1, 1), source, false) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewFromSource("QA", Rows(1, 1), source, false) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 90 | local-declaration | 지역 변수를 선언합니다: var saved = await f.Store.SaveNewFromSource("QA", Rows(1, 1), source, false); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: saved = await f.Store.SaveNewFromSource("QA", Rows(1, 1), source, false) |
| 91 | await | 비동기 완료를 기다립니다: await f.Store.RollbackLatest("QA", saved.FilePath) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.RollbackLatest("QA", saved.FilePath) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config")) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 92 | local-declaration | 지역 변수를 선언합니다: var fresh = new CReviewOffsetFile(Path.Combine(f.Root, "Config")); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: fresh = new CReviewOffsetFile(Path.Combine(f.Root, "Config")) |
| 93 | await | 비동기 완료를 기다립니다: await fresh.FindSourceApplication("QA", source) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await fresh.FindSourceApplication("QA", source) is null) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.FindSourceApplication("QA", source) |
| 94 | await | 비동기 완료를 기다립니다: await fresh.FindCommittedSourceApplication("QA", source) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.FindCommittedSourceApplication("QA", source) |
| 94 | local-declaration | 지역 변수를 선언합니다: var proof = await fresh.FindCommittedSourceApplication("QA", source); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: proof = await fresh.FindCommittedSourceApplication("QA", source) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(proof is not null && proof.OffsetFile == saved.FileName && File.Exists(proof.HistoryFilePath)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(proof.HistoryFilePath) |
| 97 | await | 비동기 완료를 기다립니다: await CheckAsync("invalid_latest_name_cannot_report_a_nonactive_save_as_success", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(1, 1)); File.Copy(first.FilePath, Path.Combine(Path.GetDirectoryName(f |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("invalid_latest_name_cannot_report_a_nonactive_save_as_success", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(1, 1)); File.Copy(first.FilePath, Path.Combine(Path.GetDirectoryNa… |
| 99 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(1, 1)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(1, 1)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 99 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 99 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNew("QA", Rows(1, 1)); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNew("QA", Rows(1, 1)) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Copy(first.FilePath, Path.Combine(Path.GetDirectoryName(first.FilePath)!, "Z_reviewoffset.csv")) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetDirectoryName(first.FilePath)!, "Z_reviewoffset.csv") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(first.FilePath) |
| 101 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNew("QA", Rows(2, 2))) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNew("QA", Rows(2, 2))) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(2, 2)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ActiveCount(first) == 2) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(first) |
| 103 | await | 비동기 완료를 기다립니다: await CheckAsync("history_publish_failure_preserves_previous_bytes_and_active_offset", async () => { var f = Fixture(); var firstSource = Source(f.Root, "history-first"); var first = await f.Store.SaveNewFromSource("QA", Rows(1, 1 |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("history_publish_failure_preserves_previous_bytes_and_active_offset", async () => { var f = Fixture(); var firstSource = Source(f.Root, "history-first"); var first = await f.Store.SaveNewFromSource("QA", Rows(… |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "history-first") |
| 105 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 105 | local-declaration | 지역 변수를 선언합니다: var firstSource = Source(f.Root, "history-first"); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: firstSource = Source(f.Root, "history-first") |
| 106 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewFromSource("QA", Rows(1, 1), firstSource, false) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewFromSource("QA", Rows(1, 1), firstSource, false) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 106 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNewFromSource("QA", Rows(1, 1), firstSource, false); |
| 106 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNewFromSource("QA", Rows(1, 1), firstSource, false) |
| 107 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", firstSource) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", firstSource) |
| 107 | local-declaration | 지역 변수를 선언합니다: var history = (await f.Store.FindSourceApplication("QA", firstSource))!.HistoryFilePath; |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: history = (await f.Store.FindSourceApplication("QA", firstSource))!.HistoryFilePath |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(history) |
| 108 | local-declaration | 지역 변수를 선언합니다: var originalBytes = File.ReadAllBytes(history); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: originalBytes = File.ReadAllBytes(history) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(history, FileMode.Open, FileAccess.Read, FileShare.Read) |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: reader = new FileStream(history, FileMode.Open, FileAccess.Read, FileShare.Read) |
| 109 | using | 자원 사용과 정리 범위를 지정합니다: using (var reader = new FileStream(history, FileMode.Open, FileAccess.Read, FileShare.Read)) |
| 110 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewFromSource("QA", Rows(2, 2), Source(f.Root, "history-next"), false)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewFromSource("QA", Rows(2, 2), Source(f.Root, "history-next"), false)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewFromSource("QA", Rows(2, 2), Source(f.Root, "history-next"), false) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "history-next") |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.ReadAllBytes(history).SequenceEqual(originalBytes)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(history).SequenceEqual(originalBytes) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(history) |
| 112 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Store.LoadLatest("QA")).FilePath == first.FilePath && ActiveCount(first) == 1) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(first) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!Directory.EnumerateFiles(Path.GetDirectoryName(first.FilePath)!, "*.tmp", SearchOption.AllDirectories).Any()) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.GetDirectoryName(first.FilePath)!, "*.tmp", SearchOption.AllDirectories).Any() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.GetDirectoryName(first.FilePath)!, "*.tmp", SearchOption.AllDirectories) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(first.FilePath) |
| 115 | await | 비동기 완료를 기다립니다: await CheckAsync("cooperating_process_lock_wait_is_cancellable", async () => { var f = Fixture(); var path = Path.Combine(f.Root, ".reviewoffset.lock.tmp"); using (var held = new FileStream(path, FileMode.OpenOrCreate, FileAccess. |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cooperating_process_lock_wait_is_cancellable", async () => { var f = Fixture(); var path = Path.Combine(f.Root, ".reviewoffset.lock.tmp"); using (var held = new FileStream(path, FileMode.OpenOrCreate, FileAcc… |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, ".reviewoffset.lock.tmp") |
| 117 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 117 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(f.Root, ".reviewoffset.lock.tmp"); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(f.Root, ".reviewoffset.lock.tmp") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose) |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: held = new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose) |
| 118 | using | 자원 사용과 정리 범위를 지정합니다: using (var held = new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource(120) |
| 120 | using-declaration | 정리할 자원을 선언합니다: using var c = new CancellationTokenSource(120); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: c = new CancellationTokenSource(120) |
| 121 | assignment | 값을 대상에 대입합니다: cancelled = true |
| 121 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA", c.Token) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA", c.Token) |
| 121 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 121 | local-declaration | 지역 변수를 선언합니다: var cancelled = false; |
| 121 | try | 예외 처리 범위입니다: try |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: cancelled = false |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cancelled) |
| 124 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!File.Exists(path)) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(path) |
| 126 | await | 비동기 완료를 기다립니다: await CheckAsync("another_process_waits_for_the_same_store_file_lease", async () => { var f = Fixture(); var path = Path.Combine(f.Root, ".reviewoffset.lock.tmp"); var output = Path.Combine(f.Root, "probe.loaded"); var info = new  |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("another_process_waits_for_the_same_store_file_lease", async () => { var f = Fixture(); var path = Path.Combine(f.Root, ".reviewoffset.lock.tmp"); var output = Path.Combine(f.Root, "probe.loaded"); var info = … |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, ".reviewoffset.lock.tmp") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "probe.loaded") |
| 128 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 128 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(f.Root, ".reviewoffset.lock.tmp"); |
| 128 | local-declaration | 지역 변수를 선언합니다: var output = Path.Combine(f.Root, "probe.loaded"); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(f.Root, ".reviewoffset.lock.tmp") |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: output = Path.Combine(f.Root, "probe.loaded") |
| 129 | assignment | 값을 대상에 대입합니다: UseShellExecute = false |
| 129 | assignment | 값을 대상에 대입합니다: CreateNoWindow = true |
| 129 | assignment | 값을 대상에 대입합니다: WindowStyle = ProcessWindowStyle.Hidden |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ProcessStartInfo(Environment.ProcessPath!) { UseShellExecute = false, CreateNoWindow = true, WindowStyle = ProcessWindowStyle.Hidden } |
| 129 | local-declaration | 지역 변수를 선언합니다: var info = new ProcessStartInfo(Environment.ProcessPath!) { UseShellExecute = false, CreateNoWindow = true, WindowStyle = ProcessWindowStyle.Hidden }; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: info = new ProcessStartInfo(Environment.ProcessPath!) { UseShellExecute = false, CreateNoWindow = true, WindowStyle = ProcessWindowStyle.Hidden } |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.ArgumentList.Add("--probe-store-load") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.ArgumentList.Add(Path.Combine(f.Root, "Config")) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: info.ArgumentList.Add(output) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose) |
| 131 | using-declaration | 정리할 자원을 선언합니다: using var held = new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: held = new FileStream(path, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.None, 1, FileOptions.DeleteOnClose) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Process.Start(info) |
| 132 | using-declaration | 정리할 자원을 선언합니다: using var peer = Process.Start(info)!; |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: peer = Process.Start(info)! |
| 133 | await | 비동기 완료를 기다립니다: await Task.Delay(25) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(output + ".started") |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(25) |
| 133 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < 200 && !File.Exists(output + ".started"); i++) |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 134 | await | 비동기 완료를 기다립니다: await Task.Delay(150) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(File.Exists(output + ".started")) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(output + ".started") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(150) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!File.Exists(output)) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(output) |
| 135 | await | 비동기 완료를 기다립니다: await peer.WaitForExitAsync().WaitAsync(TimeSpan.FromSeconds(10)) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: held.Dispose() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: peer.WaitForExitAsync().WaitAsync(TimeSpan.FromSeconds(10)) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: peer.WaitForExitAsync() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(10) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(peer.ExitCode == 0 && File.Exists(output)) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(output) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunHardeningCases"]
 N0["L109 using"]
 M -->|포함| N0
 N1["L118 using"]
 M -->|포함| N1
 N2["L121 catch"]
 N1 -->|포함| N2
 N3["L121 try"]
 N1 -->|포함| N3
 N4["L133 for"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Write` · L34–34

[tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Write(Drilling.File.ReviewOffset.CReviewOffsetFile, string, int) |
| 접근/수식자 | Private / async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:132:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| store | Drilling.File.ReviewOffset.CReviewOffsetFile | None | False /  |
| source | string | None | False /  |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 34 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | await | 비동기 완료를 기다립니다: await store.SaveNewIfUnchanged("QA", a.FilePath, Rows(value, value), source) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: store.SaveNewIfUnchanged("QA", a.FilePath, Rows(value, value), source) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(value, value) |
| 34 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 34 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Write"]
 N0["L34 catch"]
 M -->|포함| N0
 N1["L34 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Hash` · L139–139

[tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs#L139-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.Hash(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs:132:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 139 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(path))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 139 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 139 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 139 | File.ReadAllBytes | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(path))).ToLowerInvariant() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(path))) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(path)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BridgeWriterHarness/HardeningCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
