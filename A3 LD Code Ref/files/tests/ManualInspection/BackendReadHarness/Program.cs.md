# tests/ManualInspection/BackendReadHarness/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | a3cfbafc9858bf51841f87df342f28df084015d3add0bab62f1b793c205ea452 |
| 파일 분류 | code |
| 원본 크기/행 | 32,742 bytes / 378 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/1eeee27b1d852312ad92.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 14–378 | Program |
| Fixture | ClassDeclaration | 324–351 | Fixture |
| Results | ClassDeclaration | 352–361 | Results: CReviewResultFileBase |
| SettingsFile | ClassDeclaration | 362–367 | SettingsFile: CSettingFileBase |
| RecipesFile | ClassDeclaration | 368–377 | RecipesFile: CRecipeFileBase |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Checks | FieldDeclaration | L16–16 | System.Collections.Generic.List<object> Program.Checks |
| Failures | FieldDeclaration | L17–17 | int Program.Failures |
| Check | MethodDeclaration | L18–22 | System.Threading.Tasks.Task Program.Check(string, System.Func<System.Threading.Tasks.Task>) |
| True | MethodDeclaration | L23–23 | void Program.True(bool) |
| Reject | MethodDeclaration | L24–28 | System.Threading.Tasks.Task Program.Reject(System.Func<System.Threading.Tasks.Task>) |
| Main | MethodDeclaration | L29–307 | System.Threading.Tasks.Task<int> Program.Main(string[]) |
| Run | LocalFunctionStatement | L35–36 | string Run(System.DateTimeOffset, double, string, string) |
| Resolve | LocalFunctionStatement | L45–46 | (Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? Completion, bool Ambiguous) Resolve(string?, System.DateTimeOffset?, Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION?) |
| Engine | MethodDeclaration | L308–309 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Program.Engine(Drilling.UI.Menu.Menus.CManualInspectionSource) |
| ExplicitFile | MethodDeclaration | L310–323 | System.Threading.Tasks.Task<(Program.Fixture Fixture, string Path)> Program.ExplicitFile(string, bool) |
| Root | FieldDeclaration | L326–326 | string Program.Fixture.Root |
| Selected | FieldDeclaration | L327–327 | string Program.Fixture.Selected |
| SettingRows | FieldDeclaration | L328–328 | Drilling.Common.Managers.ST_SYSTEM_PARAMETER[] Program.Fixture.SettingRows |
| Recipe | FieldDeclaration | L329–329 | Drilling.Common.Managers.ST_RECIPE_DEFINITION Program.Fixture.Recipe |
| Settings | FieldDeclaration | L330–330 | Drilling.Common.Managers.CSettingManager Program.Fixture.Settings |
| Review | FieldDeclaration | L331–331 | Drilling.Common.Review.CReviewManager Program.Fixture.Review |
| Results | FieldDeclaration | L332–332 | Program.Results Program.Fixture.Results |
| Offsets | FieldDeclaration | L333–333 | Drilling.File.ReviewOffset.CReviewOffsetFile Program.Fixture.Offsets |
| Backend | FieldDeclaration | L334–334 | Drilling.UI.Menu.Menus.CManualInspectionBackend Program.Fixture.Backend |
| .ctor | ConstructorDeclaration | L335–350 | Program.Fixture.Fixture(System.Collections.Generic.Dictionary<string, string>?, System.Collections.Generic.Dictionary<string, string>?) |
| RootPath | PropertyDeclaration | L354–354 | string Program.Results.RootPath |
| OnList | FieldDeclaration | L355–355 | System.Func<System.Threading.Tasks.Task>? Program.Results.OnList |
| Catalog | FieldDeclaration | L356–356 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Program.Results.Catalog |
| Files | FieldDeclaration | L357–357 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Program.Results.Files |
| ListCorrectionResults | MethodDeclaration | L358–358 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Program.Results.ListCorrectionResults(System.Threading.CancellationToken) |
| Load | MethodDeclaration | L359–359 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Program.Results.Load(string, System.Threading.CancellationToken) |
| Save | MethodDeclaration | L360–360 | System.Threading.Tasks.Task Program.Results.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) |
| Load | MethodDeclaration | L364–364 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> Program.SettingsFile.Load(Drilling.Common.Managers.EN_SETTING_TAB, System.Threading.CancellationToken) |
| Save | MethodDeclaration | L365–365 | void Program.SettingsFile.Save(Drilling.Common.Managers.EN_SETTING_TAB, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, System.Threading.CancellationToken) |
| LoadHistory | MethodDeclaration | L366–366 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SETTING_HISTORY> Program.SettingsFile.LoadHistory(Drilling.Common.Managers.EN_SETTING_TAB, System.Threading.CancellationToken) |
| LoadAll | MethodDeclaration | L370–370 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Program.RecipesFile.LoadAll(System.Threading.CancellationToken) |
| Find | MethodDeclaration | L371–371 | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Program.RecipesFile.Find(string, System.Threading.CancellationToken) |
| Save | MethodDeclaration | L372–372 | System.Threading.Tasks.Task Program.RecipesFile.Save(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Threading.CancellationToken) |
| Rename | MethodDeclaration | L373–373 | System.Threading.Tasks.Task Program.RecipesFile.Rename(string, string, System.Threading.CancellationToken) |
| Delete | MethodDeclaration | L374–374 | System.Threading.Tasks.Task Program.RecipesFile.Delete(string, System.Threading.CancellationToken) |
| LoadHistory | MethodDeclaration | L375–375 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> Program.RecipesFile.LoadHistory(System.Threading.CancellationToken) |
| RecordSelection | MethodDeclaration | L376–376 | System.Threading.Tasks.Task Program.RecipesFile.RecordSelection(string, string, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Checks` · L16–16

[tests/ManualInspection/BackendReadHarness/Program.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.Checks |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: Checks = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Failures` · L17–17

[tests/ManualInspection/BackendReadHarness/Program.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Failures |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Check` · L18–22

[tests/ManualInspection/BackendReadHarness/Program.cs:18–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L18-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Check(string, System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| test | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | test | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 20 | Checks.Add | unresolved | None |
| 20 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 21 | Checks.Add | unresolved | None |
| 21 | e.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 21 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | await | 비동기 완료를 기다립니다: await test() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: test() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Checks.Add(new { name, passed = true }) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("PASS " + name) |
| 20 | try | 예외 처리 범위입니다: try |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Checks.Add(new { name, passed = false, error = e.ToString() }) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.ToString() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("FAIL " + name + ": " + e.Message) |
| 21 | catch | 지정 예외를 처리합니다: catch (Exception e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Check"]
 N0["L20 try"]
 M -->|포함| N0
 N1["L21 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `True` · L23–23

[tests/ManualInspection/BackendReadHarness/Program.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.True(bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| condition | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Assertion failed") |
| 23 | if | 조건에 따라 분기합니다: if (!condition) |
| 23 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Assertion failed"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["True"]
 N0["L23 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Reject` · L24–28

[tests/ManualInspection/BackendReadHarness/Program.cs:24–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L24-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Reject(System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | action | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 27 | new Exception | resolved | System.Exception.Exception(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | await | 비동기 완료를 기다립니다: await action() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 26 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 26 | catch | 지정 예외를 처리합니다: catch (InvalidDataException) |
| 26 | catch | 지정 예외를 처리합니다: catch (CReviewOffsetValidationException) |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 26 | try | 예외 처리 범위입니다: try |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Exception("Expected rejection") |
| 27 | throw | 예외를 발생/전달합니다: throw new Exception("Expected rejection"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Reject"]
 N0["L26 catch"]
 M -->|포함| N0
 N1["L26 catch"]
 M -->|포함| N1
 N2["L26 catch"]
 M -->|포함| N2
 N3["L26 try"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Main` · L29–307

[tests/ManualInspection/BackendReadHarness/Program.cs:29–307](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L29-L307)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<int> Program.Main(string[]) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<int> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 34 | DateTimeOffset.Parse | resolved | System.DateTimeOffset System.DateTimeOffset.Parse(string) |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | at.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Run | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Check | candidate | OverloadResolutionFailure |
| 43 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 44 | DateTimeOffset.Parse | resolved | System.DateTimeOffset System.DateTimeOffset.Parse(string) |
| 44 | new ST_MANUAL_MOF_COMPLETION | resolved | Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION.ST_MANUAL_MOF_COMPLETION(System.DateTimeOffset, double, double) · Drilling.Common/Station/CStationProcess.cs:6036 |
| 47 | Resolve | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | at.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 47 | True | candidate | OverloadResolutionFailure |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | Resolve | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | at.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | Resolve | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | Resolve | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | at.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | Resolve | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Check | candidate | OverloadResolutionFailure |
| 54 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 54 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | source.AppliedOffsetKeys.Single | unresolved | None |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | source.Context.RevisionId.Contains | resolved | bool string.Contains(string) |
| 60 | Check | candidate | OverloadResolutionFailure |
| 62 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 63 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 63 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 64 | f.Offsets.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 64 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 65 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 65 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 66 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 66 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 66 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string SourcePath, string BaseRevision,  RunId, string PointKey, string MeasurementToken>>(<anonymous type: string SourcePath, string BaseRevision,  RunId, string PointKey, string MeasurementToken>, System.Text.Json.JsonSerializerOptions?) |
| 67 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | source.Description.Contains | resolved | bool string.Contains(string) |
| 68 | source.Points.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 69 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 69 | source.Description.Contains | resolved | bool string.Contains(string) |
| 69 | source.Points.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Count<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 70 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 71 | method.Invoke | candidate | OverloadResolutionFailure |
| 71 | saved.SavedAt.AddSeconds | unresolved | None |
| 72 | True | candidate | OverloadResolutionFailure |
| 73 | f.Offsets.RollbackLatest | candidate | OverloadResolutionFailure |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | Check | candidate | OverloadResolutionFailure |
| 78 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 79 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 79 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 79 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 80 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 81 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 81 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string SourcePath, string BaseRevision,  RunId, string PointKey, string MeasurementToken>>(<anonymous type: string SourcePath, string BaseRevision,  RunId, string PointKey, string MeasurementToken>, System.Text.Json.JsonSerializerOptions?) |
| 81 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 82 | True | candidate | OverloadResolutionFailure |
| 82 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 84 | True | candidate | OverloadResolutionFailure |
| 84 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Check | candidate | OverloadResolutionFailure |
| 88 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 91 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 91 | engine.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 92 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 93 | engine.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 93 | engine.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 94 | Path.Combine | candidate | OverloadResolutionFailure |
| 94 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 94 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 94 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 95 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Session>>(<anonymous type: Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Session>, System.Text.Json.JsonSerializerOptions?) |
| 95 | engine.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 95 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 96 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | loaded.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 97 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 99 | Check | candidate | OverloadResolutionFailure |
| 101 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 101 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | System.IO.File.ReadAllTextAsync | candidate | OverloadResolutionFailure |
| 104 | text.Replace | unresolved | None |
| 104 | True | candidate | OverloadResolutionFailure |
| 105 | System.IO.File.GetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 106 | System.IO.File.WriteAllTextAsync | candidate | OverloadResolutionFailure |
| 106 | System.IO.File.SetLastWriteTimeUtc | candidate | OverloadResolutionFailure |
| 107 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | f.Backend.EnsureCurrentAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | fresh.AppliedOffsetKeys.Single | unresolved | None |
| 111 | Check | candidate | OverloadResolutionFailure |
| 113 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Check | candidate | OverloadResolutionFailure |
| 118 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | f.SettingRows.Select(p => p.Key == "STAGE_SCAN_DIRECTION_Y" ? p with { Value = "1" } : p).ToArray | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.ToArray<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>() |
| 119 | f.SettingRows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.Select<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Func<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 119 | f.Settings.ReloadSection | candidate | OverloadResolutionFailure |
| 120 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Check | candidate | OverloadResolutionFailure |
| 124 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 124 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Check | candidate | OverloadResolutionFailure |
| 129 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 130 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA.ST_REVIEW_RESULT_FILE_DATA(string, string, string, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>) · Drilling.Common/Review/CReviewManager.cs:4249 |
| 131 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Check | candidate | OverloadResolutionFailure |
| 135 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 137 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 138 | actualFile.Save | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.ReviewResult.CReviewResultFile.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:121 |
| 138 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_DATA.ST_REVIEW_RESULT_DATA(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.DateTimeOffset, string, string) · Drilling.Common/Review/CReviewManager.cs:4227 |
| 140 | actualFile.Load | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.File.ReviewResult.CReviewResultFile.Load(string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:61 |
| 141 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | True | candidate | OverloadResolutionFailure |
| 143 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 144 | True | candidate | OverloadResolutionFailure |
| 144 | Math.Abs | resolved | double System.Math.Abs(double) |
| 144 | Math.Abs | resolved | double System.Math.Abs(double) |
| 146 | Check | candidate | OverloadResolutionFailure |
| 150 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 152 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 152 | actual.Save | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.ReviewResult.CReviewResultFile.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:121 |
| 152 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_DATA.ST_REVIEW_RESULT_DATA(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.DateTimeOffset, string, string) · Drilling.Common/Review/CReviewManager.cs:4227 |
| 153 | actual.Load | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.File.ReviewResult.CReviewResultFile.Load(string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:61 |
| 153 | file.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Single<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>() |
| 155 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | Check | candidate | OverloadResolutionFailure |
| 162 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 163 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 163 | actual.Save | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.ReviewResult.CReviewResultFile.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:121 |
| 163 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_DATA.ST_REVIEW_RESULT_DATA(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.DateTimeOffset, string, string) · Drilling.Common/Review/CReviewManager.cs:4227 |
| 164 | actual.Load | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.File.ReviewResult.CReviewResultFile.Load(string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:61 |
| 164 | file.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Single<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>() |
| 166 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 169 | Check | candidate | OverloadResolutionFailure |
| 173 | ExplicitFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 174 | True | candidate | OverloadResolutionFailure |
| 175 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 175 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 175 | True | candidate | OverloadResolutionFailure |
| 175 | engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 176 | engine.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 176 | True | candidate | OverloadResolutionFailure |
| 176 | write.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 176 | write.ConsumedMeasurements.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 177 | engine.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 178 | True | candidate | OverloadResolutionFailure |
| 178 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 178 | engine.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 181 | Check | candidate | OverloadResolutionFailure |
| 183 | ExplicitFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 184 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 185 | engine.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 185 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 186 | True | candidate | OverloadResolutionFailure |
| 187 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 187 | True | candidate | OverloadResolutionFailure |
| 187 | engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 189 | Check | candidate | OverloadResolutionFailure |
| 191 | ExplicitFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 192 | True | candidate | OverloadResolutionFailure |
| 193 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 193 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 193 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE>) |
| 193 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 194 | new ST_MANUAL_MEASUREMENT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 195 | engine.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 195 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 195 | True | candidate | OverloadResolutionFailure |
| 195 | engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 197 | Check | candidate | OverloadResolutionFailure |
| 199 | ExplicitFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 200 | source.Points.Select(p=>p with{AdoptedFileMeasurement=null}).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 200 | source.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 201 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 201 | True | candidate | OverloadResolutionFailure |
| 201 | engine.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 202 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE>) |
| 202 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 204 | Check | candidate | OverloadResolutionFailure |
| 206 | ExplicitFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | source.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 207 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | engine.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 207 | True | candidate | OverloadResolutionFailure |
| 207 | engine.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 207 | engine.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 208 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 208 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |
| 208 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 209 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 209 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 210 | f.Review.CreateAllPlan(f.Recipe,11).Points.Single | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Single<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 210 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 211 | CManualInspectionCoordinateBridge.ToFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45 |
| 212 | f.Offsets.SaveNewFromSource | candidate | OverloadResolutionFailure |
| 213 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 213 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 213 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string SourcePath, string BaseRevision, string RunId, string PointKey, string MeasurementToken>>(<anonymous type: string SourcePath, string BaseRevision, string RunId, string PointKey, string MeasurementToken>, System.Text.Json.JsonSerializerOptions?) |
| 214 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | True | candidate | OverloadResolutionFailure |
| 214 | f.Backend.ConsumedMeasurements.Any | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Any<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 215 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | next.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 215 | next.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 215 | True | candidate | OverloadResolutionFailure |
| 215 | next.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 216 | True | candidate | OverloadResolutionFailure |
| 216 | next.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 218 | Check | candidate | OverloadResolutionFailure |
| 220 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | True | candidate | OverloadResolutionFailure |
| 222 | True | candidate | OverloadResolutionFailure |
| 222 | source.CellLayouts.SelectMany(c=>c.BoundaryMm).All | unresolved | None |
| 222 | source.CellLayouts.SelectMany | unresolved | None |
| 222 | double.IsFinite | candidate | OverloadResolutionFailure |
| 222 | double.IsFinite | candidate | OverloadResolutionFailure |
| 224 | Check | candidate | OverloadResolutionFailure |
| 226 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 227 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 228 | key.LastIndexOf | resolved | int string.LastIndexOf(char) |
| 229 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 229 | True | candidate | OverloadResolutionFailure |
| 231 | Check | candidate | OverloadResolutionFailure |
| 233 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 233 | f.Review.CreateAllPlan(f.Recipe, 11).Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 233 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 234 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 235 | file.Save | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.ReviewResult.CReviewResultFile.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:121 |
| 235 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_DATA.ST_REVIEW_RESULT_DATA(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.DateTimeOffset, string, string) · Drilling.Common/Review/CReviewManager.cs:4227 |
| 235 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 236 | file.ListCorrectionResults | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Drilling.File.ReviewResult.CReviewResultFile.ListCorrectionResults(System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:13 |
| 237 | file.Load | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.File.ReviewResult.CReviewResultFile.Load(string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:61 |
| 238 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 239 | True | candidate | OverloadResolutionFailure |
| 239 | source.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 241 | Check | candidate | OverloadResolutionFailure |
| 243 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 243 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 244 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 244 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action) |
| 246 | Check | candidate | OverloadResolutionFailure |
| 248 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 248 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 249 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 249 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 250 | True | candidate | OverloadResolutionFailure |
| 251 | source.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 252 | source.Values.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 253 | engine.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 254 | True | candidate | OverloadResolutionFailure |
| 254 | preview.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 256 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 256 | f.Backend.ExecutePointAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 257 | True | candidate | OverloadResolutionFailure |
| 257 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 259 | Check | candidate | OverloadResolutionFailure |
| 261 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 261 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 262 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 263 | f.Offsets.SaveNew | candidate | OverloadResolutionFailure |
| 263 | plan.Points.Where(p=>p.HeadNo>0).Select(p=> new ST_REVIEW_OFFSET_ROW(p.CellNo,CReviewShotNameFormatter.ToMatrixName(p.ShotNo,p.PixelCountX),0,0) { IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true }).ToArray | unresolved | None |
| 263 | plan.Points.Where(p=>p.HeadNo>0).Select | candidate | OverloadResolutionFailure |
| 263 | plan.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 264 | new ST_REVIEW_OFFSET_ROW | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 264 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 266 | f.Backend.LoadAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 266 | Engine | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 267 | before.Points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, (int CellNo, int HeadNo, int ShotNo, int BeamNo, double XMm, double YMm, bool Masked)> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, (int CellNo, int HeadNo, int ShotNo, int BeamNo, double XMm, double YMm, bool Masked)>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, (int CellNo, int HeadNo, int ShotNo, int BeamNo, double XMm, double YMm, bool Masked)>) |
| 268 | True | candidate | OverloadResolutionFailure |
| 268 | source.Points.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 270 | source.Points.Where(p=>!p.Masked).Select(p=>p.Key).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 270 | source.Points.Where(p=>!p.Masked).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>) |
| 270 | source.Points.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Where<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 271 | True | candidate | OverloadResolutionFailure |
| 271 | engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,targets).Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 271 | engine.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 272 | Reject | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | f.Backend.ExecutePointAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 273 | True | candidate | OverloadResolutionFailure |
| 273 | (await f.Offsets.LoadLatest("QA")).Rows.All | unresolved | None |
| 273 | f.Offsets.LoadLatest | candidate | OverloadResolutionFailure |
| 275 | RunPortableOffsetChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 276 | RunMeasurementStateChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 277 | RunBulkHistoryChecks | candidate | OverloadResolutionFailure |
| 278 | RunRepresentativeChecks | candidate | OverloadResolutionFailure |
| 279 | RunNativeFirstLoadChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | RunMonitorDisplayChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 281 | RunMonitorShotDetailChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 282 | RunRecipeDisplayChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 283 | MasterCompatibilityCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 284 | RunFinalOffsetParityChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 285 | RunFinalOffsetSnapshotChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 286 | RunRepresentativeApplyCsvChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 287 | RunBulkFinalConsistencyCsvChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 288 | RunCellCsvWorkflowCsvChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 289 | RunOffsetCsvTransferChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 290 | RunReplacementWorkflowCsvChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 291 | RunMonitorFinalConsistencyChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | RunNativeIoSchedulingChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | RunCurrentPositionMatchChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 294 | RunInitMeasureMonitorChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 295 | Check | candidate | OverloadResolutionFailure |
| 297 | True | candidate | OverloadResolutionFailure |
| 297 | AppDomain.CurrentDomain.GetAssemblies().Any | resolved | bool System.Collections.Generic.IEnumerable<System.Reflection.Assembly>.Any<System.Reflection.Assembly>(System.Func<System.Reflection.Assembly, bool>) |
| 297 | AppDomain.CurrentDomain.GetAssemblies | resolved | System.Reflection.Assembly[] System.AppDomain.GetAssemblies() |
| 297 | new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib" }.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 297 | (a.GetName().Name ?? "").Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 297 | a.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |
| 300 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 300 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 300 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 301 | new[]{typeof(CManualInspectionBackend).Assembly,typeof(CManualInspectionWorkspace).Assembly}.Distinct() .ToDictionary | resolved | System.Collections.Generic.Dictionary<string, <anonymous type: string path, string sha256>> System.Collections.Generic.IEnumerable<System.Reflection.Assembly>.ToDictionary<System.Reflection.Assembly, string, <anonymous type: string path, string sha256>>(System.Func<System.Reflection.Assembly, string>, System.Func<System.Reflection.Assembly, <anonymous type: string path, string sha256>>) |
| 301 | new[]{typeof(CManualInspectionBackend).Assembly,typeof(CManualInspectionWorkspace).Assembly}.Distinct | resolved | System.Collections.Generic.IEnumerable<System.Reflection.Assembly> System.Collections.Generic.IEnumerable<System.Reflection.Assembly>.Distinct<System.Reflection.Assembly>() |
| 302 | a.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |
| 302 | Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(System.IO.File.ReadAllBytes(a.Location))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 302 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 302 | System.Security.Cryptography.SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 302 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 303 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 303 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  count, int failed, Program.Checks tests, System.Collections.Generic.Dictionary<string, <anonymous type: string path, string sha256>> productionAssemblies, string scope>>(<anonymous type: bool passed,  count, int failed, Program.Checks tests, System.Collections.Generic.Dictionary<string, <anonymous type: string path, string sha256>> productionAssemblies, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 305 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | await | 비동기 완료를 기다립니다: await Check("reused_host_product_ids_still_separate_new_physical_runs", () => { var method = typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity", System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingFlags |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("reused_host_product_ids_still_separate_new_physical_runs", () => { var method = typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity", System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingF… |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity", System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingFlags.Static) |
| 33 | local-declaration | 지역 변수를 선언합니다: var method = typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity", System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingFlags.Static)!; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: method = typeof(CManualInspectionBackend).GetMethod("CreateRunIdentity", System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingFlags.Static)! |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Parse("2026-11-20T10:00:00+09:00") |
| 34 | local-declaration | 지역 변수를 선언합니다: var at = DateTimeOffset.Parse("2026-11-20T10:00:00+09:00"); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: at = DateTimeOffset.Parse("2026-11-20T10:00:00+09:00") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Run(at) != Run(at.AddSeconds(1))) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at.AddSeconds(1)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: at.AddSeconds(1) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Run(at) != Run(at, shift: 1)) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at, shift: 1) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Run(at) != Run(at, recipe: "OTHER")) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at, recipe: "OTHER") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Run(at) != Run(at, product: "HOST-2")) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at, product: "HOST-2") |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Run(at) == Run(at)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Run(at) |
| 39 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 41 | await | 비동기 완료를 기다립니다: await Check("unproven_other_recipe_completion_shift_never_authorizes_movement", () => { var method=typeof(CManualInspectionBackend).GetMethod("ResolveCompletion",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFl |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unproven_other_recipe_completion_shift_never_authorizes_movement", () => { var method=typeof(CManualInspectionBackend).GetMethod("ResolveCompletion",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.Bindi… |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("ResolveCompletion",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Static) |
| 43 | local-declaration | 지역 변수를 선언합니다: var method=typeof(CManualInspectionBackend).GetMethod("ResolveCompletion",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Static)!; |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: method=typeof(CManualInspectionBackend).GetMethod("ResolveCompletion",System.Reflection.BindingFlags.NonPublic&#124;System.Reflection.BindingFlags.Static)! |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Parse("2026-11-20T10:00:00+09:00") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MOF_COMPLETION(at,1,2) |
| 44 | local-declaration | 지역 변수를 선언합니다: var at=DateTimeOffset.Parse("2026-11-20T10:00:00+09:00"); |
| 44 | local-declaration | 지역 변수를 선언합니다: var c=new ST_MANUAL_MOF_COMPLETION(at,1,2); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: at=DateTimeOffset.Parse("2026-11-20T10:00:00+09:00") |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: c=new ST_MANUAL_MOF_COMPLETION(at,1,2) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resolve("OTHER",at.AddMinutes(-1),c) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: at.AddMinutes(-1) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(mismatch.Completion is null&&mismatch.Ambiguous) |
| 47 | local-declaration | 지역 변수를 선언합니다: var mismatch=Resolve("OTHER",at.AddMinutes(-1),c); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: mismatch=Resolve("OTHER",at.AddMinutes(-1),c) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Resolve("QA",at.AddMinutes(-1),c)==(c,false)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resolve("QA",at.AddMinutes(-1),c) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: at.AddMinutes(-1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Resolve(null,null,c)==(c,false)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resolve(null,null,c) |
| 49 | assignment | 값을 대상에 대입합니다: ShiftOffsetX=0 |
| 49 | assignment | 값을 대상에 대입합니다: ShiftOffsetY=0 |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Resolve("QA",at.AddMinutes(1),c)==(null,false)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resolve("QA",at.AddMinutes(1),c) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: at.AddMinutes(1) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Resolve("OTHER",null,c with {ShiftOffsetX=0,ShiftOffsetY=0})==(null,false)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Resolve("OTHER",null,c with {ShiftOffsetX=0,ShiftOffsetY=0}) |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 52 | await | 비동기 완료를 기다립니다: await Check("actual_backend_loads_real_recipe_planner_and_explicit_zero_history", async () => { var f = new Fixture(); await f.Offsets.SaveNew("QA", [new(1, "A1", 0, 0) { IsDesignCoordinate = true }]); var source = await f.Backend |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_backend_loads_real_recipe_planner_and_explicit_zero_history", async () => { var f = new Fixture(); await f.Offsets.SaveNew("QA", [new(1, "A1", 0, 0) { IsDesignCoordinate = true }]); var source = await f.Bac… |
| 54 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 54 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA", [new(1, "A1", 0, 0) { IsDesignCoordinate = true }]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA", [new(1, "A1", 0, 0) { IsDesignCoordinate = true }]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, "A1", 0, 0) { IsDesignCoordinate = true } |
| 54 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 55 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null, default) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 55 | local-declaration | 지역 변수를 선언합니다: var source = await f.Backend.LoadAsync(null, default); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: source = await f.Backend.LoadAsync(null, default) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(source.Points.Count > 1 && source.Points.Any(p => !p.Masked)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Any(p => !p.Masked) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(source.AppliedOffsetKeys.Count == 1 && source.Values[source.AppliedOffsetKeys.Single()].XUm == 0) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.AppliedOffsetKeys.Single() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(source.Context.RevisionId.Contains("&#124;SHA256:") && source.ImportedResults.Count == 0) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Context.RevisionId.Contains("&#124;SHA256:") |
| 60 | await | 비동기 완료를 기다립니다: await Check("old_version_committed_history_is_preserved_without_blocking_fresh_current_work", async () => { var f = new Fixture(); var legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;"); var markerSource = Path.Combine( |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("old_version_committed_history_is_preserved_without_blocking_fresh_current_work", async () => { var f = new Fixture(); var legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;"); var markerSource = Path.Comb… |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest("QA&#124;&#124;&#124;") |
| 62 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 62 | local-declaration | 지역 변수를 선언합니다: var legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;"); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;") |
| 63 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(markerSource, "legacy source") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "source.json") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(markerSource, "legacy source") |
| 63 | local-declaration | 지역 변수를 선언합니다: var markerSource = Path.Combine(f.Root, "source.json"); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: markerSource = Path.Combine(f.Root, "source.json") |
| 64 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 64 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNewFromSource("QA", [new(1,"A1",.002,.003) { IsDesignCoordinate = true }], markerSource, false) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewFromSource("QA", [new(1,"A1",.002,.003) { IsDesignCoordinate = true }], markerSource, false) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"A1",.002,.003) { IsDesignCoordinate = true } |
| 64 | local-declaration | 지역 변수를 선언합니다: var saved = await f.Offsets.SaveNewFromSource("QA", [new(1,"A1",.002,.003) { IsDesignCoordinate = true }], markerSource, false); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: saved = await f.Offsets.SaveNewFromSource("QA", [new(1,"A1",.002,.003) { IsDesignCoordinate = true }], markerSource, false) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(legacy)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(legacy) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(dir) |
| 65 | local-declaration | 지역 변수를 선언합니다: var dir = Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(legacy)); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: dir = Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(legacy)) |
| 66 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(Path.Combine(dir,"point-old.json"),JsonSerializer.Serialize(new { SourcePath=markerSource,BaseRevision="INITIAL_ZERO",RunId=legacy,PointKey="OLD-POINT",MeasurementToken="OLD-TOKEN" })) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(Path.Combine(dir,"point-old.json"),JsonSerializer.Serialize(new { SourcePath=markerSource,BaseRevision="INITIAL_ZERO",RunId=legacy,PointKey="OLD-POINT",MeasurementToken="OLD-TOKEN" })) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(dir,"point-old.json") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { SourcePath=markerSource,BaseRevision="INITIAL_ZERO",RunId=legacy,PointKey="OLD-POINT",MeasurementToken="OLD-TOKEN" }) |
| 67 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 67 | local-declaration | 지역 변수를 선언합니다: var source = await f.Backend.LoadAsync(null,default); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: source = await f.Backend.LoadAsync(null,default) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Description.Contains("이전 작업 이력") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Any(p=>p.IsDirectMeasurement) |
| 68 | if | 조건에 따라 분기합니다: if (source.ReadOnly &#124;&#124; !source.Description.Contains("이전 작업 이력") &#124;&#124; source.Context.RunId==legacy &#124;&#124; f.Backend.ConsumedMeasurements.Count!=0 &#124;&#124; source.Points.Any(p=>p.IsDirectMeasurement)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Legacy source: readonly={source.ReadOnly}, legacy-description={source.Description.Contains("이전 작업 이력")}, changed-run={source.Context.RunId!=legacy}, receipts={f.Backend.ConsumedMeasurement… |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Description.Contains("이전 작업 이력") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Count(p=>p.IsDirectMeasurement) |
| 69 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Legacy source: readonly={source.ReadOnly}, legacy-description={source.Description.Contains("이전 작업 이력")}, changed-run={source.Context.RunId!=legacy}, receipts={f.Backend.ConsumedMeasurements.Co |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("LegacyStateReason",System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingFlags.Instance) |
| 70 | local-declaration | 지역 변수를 선언합니다: var method = typeof(CManualInspectionBackend).GetMethod("LegacyStateReason",System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingFlags.Instance)!; |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: method = typeof(CManualInspectionBackend).GetMethod("LegacyStateReason",System.Reflection.BindingFlags.NonPublic &#124; System.Reflection.BindingFlags.Instance)! |
| 71 | await | 비동기 완료를 기다립니다: await (Task<string>)method.Invoke(f.Backend,[legacy,saved.SavedAt.AddSeconds(1),source.Context,CancellationToken.None])! |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: method.Invoke(f.Backend,[legacy,saved.SavedAt.AddSeconds(1),source.Context,CancellationToken.None]) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saved.SavedAt.AddSeconds(1) |
| 71 | local-declaration | 지역 변수를 선언합니다: var reason = await (Task<string>)method.Invoke(f.Backend,[legacy,saved.SavedAt.AddSeconds(1),source.Context,CancellationToken.None])!; |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: reason = await (Task<string>)method.Invoke(f.Backend,[legacy,saved.SavedAt.AddSeconds(1),source.Context,CancellationToken.None])! |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reason.Length == 0) |
| 73 | await | 비동기 완료를 기다립니다: await f.Offsets.RollbackLatest("QA",saved.FilePath) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.RollbackLatest("QA",saved.FilePath) |
| 74 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!(await f.Backend.LoadAsync(null,default)).ReadOnly) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 76 | await | 비동기 완료를 기다립니다: await Check("old_uncommitted_reservation_does_not_invent_consumption", async () => { var f = new Fixture(); var legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;"); var dir=Path.Combine(f.Backend.StateDirectory,"ApplySou |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("old_uncommitted_reservation_does_not_invent_consumption", async () => { var f = new Fixture(); var legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;"); var dir=Path.Combine(f.Backend.StateDirectory,"Appl… |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest("QA&#124;&#124;&#124;") |
| 78 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 78 | local-declaration | 지역 변수를 선언합니다: var legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;"); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: legacy = "NATIVE:" + CManualInspectionBackend.Digest("QA&#124;&#124;&#124;") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(legacy)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(legacy) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(dir) |
| 79 | local-declaration | 지역 변수를 선언합니다: var dir=Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(legacy)); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: dir=Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(legacy)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(dir,"point-old.json") |
| 80 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(dir,"point-old.json"); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(dir,"point-old.json") |
| 81 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,JsonSerializer.Serialize(new { SourcePath=Path.Combine(f.Root,"never-saved.json"),BaseRevision="INITIAL_ZERO",RunId=legacy,PointKey="OLD",MeasurementToken="TOKEN" })) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,JsonSerializer.Serialize(new { SourcePath=Path.Combine(f.Root,"never-saved.json"),BaseRevision="INITIAL_ZERO",RunId=legacy,PointKey="OLD",MeasurementToken="TOKEN" })) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { SourcePath=Path.Combine(f.Root,"never-saved.json"),BaseRevision="INITIAL_ZERO",RunId=legacy,PointKey="OLD",MeasurementToken="TOKEN" }) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root,"never-saved.json") |
| 82 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!(await f.Backend.LoadAsync(null,default)).ReadOnly) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 83 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,"{ broken") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,"{ broken") |
| 84 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!(await f.Backend.LoadAsync(null,default)).ReadOnly && f.Backend.ConsumedMeasurements.Count==0) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 86 | await | 비동기 완료를 기다립니다: await Check("old_incomplete_session_is_preserved_without_blocking_current_recipe_measurement", async () => { var f = new Fixture();var source=await f.Backend.LoadAsync(null,default); var legacy="NATIVE:"+CManualInspectionBackend.D |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("old_incomplete_session_is_preserved_without_blocking_current_recipe_measurement", async () => { var f = new Fixture();var source=await f.Backend.LoadAsync(null,default); var legacy="NATIVE:"+CManualInspectionBacke… |
| 88 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 88 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 88 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest("QA&#124;&#124;&#124;") |
| 89 | local-declaration | 지역 변수를 선언합니다: var legacy="NATIVE:"+CManualInspectionBackend.Digest("QA&#124;&#124;&#124;"); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: legacy="NATIVE:"+CManualInspectionBackend.Digest("QA&#124;&#124;&#124;") |
| 90 | assignment | 값을 대상에 대입합니다: RunId=legacy |
| 90 | assignment | 값을 대상에 대입합니다: RevisionId="INITIAL_ZERO" |
| 90 | local-declaration | 지역 변수를 선언합니다: var oldContext=source.Context with { RunId=legacy,RevisionId="INITIAL_ZERO" }; |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: oldContext=source.Context with { RunId=legacy,RevisionId="INITIAL_ZERO" } |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Load(oldContext,source.Points,source.Values,source.Limits,source.FieldEvaluator) |
| 91 | local-declaration | 지역 변수를 선언합니다: var engine=new CManualInspectionWorkspace(); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: engine=new CManualInspectionWorkspace() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p=>!p.Masked) |
| 92 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.First(p=>!p.Masked); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.First(p=>!p.Masked) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BeginOperation(engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[point.Key])) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[point.Key]) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"Sessions",CManualInspectionBackend.Digest("QA&#124;"+legacy+"&#124;"+source.Context.CoordinateSignature+"&#124;INITIAL_ZERO")+".json") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest("QA&#124;"+legacy+"&#124;"+source.Context.CoordinateSignature+"&#124;INITIAL_ZERO") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(path)!) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 94 | local-declaration | 지역 변수를 선언합니다: var path=Path.Combine(f.Backend.StateDirectory,"Sessions",CManualInspectionBackend.Digest("QA&#124;"+legacy+"&#124;"+source.Context.CoordinateSignature+"&#124;INITIAL_ZERO")+".json"); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: path=Path.Combine(f.Backend.StateDirectory,"Sessions",CManualInspectionBackend.Digest("QA&#124;"+legacy+"&#124;"+source.Context.CoordinateSignature+"&#124;INITIAL_ZERO")+".json") |
| 95 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,oldJson) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new {Session=engine.CaptureSession()}) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CaptureSession() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,oldJson) |
| 95 | local-declaration | 지역 변수를 선언합니다: var oldJson=JsonSerializer.Serialize(new {Session=engine.CaptureSession()}); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: oldJson=JsonSerializer.Serialize(new {Session=engine.CaptureSession()}) |
| 96 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 96 | local-declaration | 지역 변수를 선언합니다: var loaded=await f.Backend.LoadAsync(null,default); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: loaded=await f.Backend.LoadAsync(null,default) |
| 97 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!loaded.ReadOnly&&loaded.Points.All(p=>!p.IsDirectMeasurement)&&await System.IO.File.ReadAllTextAsync(path)==oldJson) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Points.All(p=>!p.IsDirectMeasurement) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 99 | await | 비동기 완료를 기다립니다: await Check("same_path_offset_replacement_rejects_stale_backend_before_action", async () => { var f = new Fixture(); var saved = await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]); var source = |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_path_offset_replacement_rejects_stale_backend_before_action", async () => { var f = new Fixture(); var saved = await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]); var sour… |
| 101 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 101 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, "A1", .002, .003) { IsDesignCoordinate = true } |
| 101 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 101 | local-declaration | 지역 변수를 선언합니다: var saved = await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]); |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: saved = await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]) |
| 102 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null, default) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 102 | local-declaration | 지역 변수를 선언합니다: var source = await f.Backend.LoadAsync(null, default); |
| 102 | variable-initializer | 변수의 초기값을 지정합니다: source = await f.Backend.LoadAsync(null, default) |
| 103 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 103 | local-declaration | 지역 변수를 선언합니다: var text = await System.IO.File.ReadAllTextAsync(saved.FilePath); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: text = await System.IO.File.ReadAllTextAsync(saved.FilePath) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Replace("0.002000", "0.004000") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(text != changed) |
| 104 | local-declaration | 지역 변수를 선언합니다: var changed = text.Replace("0.002000", "0.004000"); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: changed = text.Replace("0.002000", "0.004000") |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 105 | local-declaration | 지역 변수를 선언합니다: var stamp = System.IO.File.GetLastWriteTimeUtc(saved.FilePath); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: stamp = System.IO.File.GetLastWriteTimeUtc(saved.FilePath) |
| 106 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(saved.FilePath, changed) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(saved.FilePath, changed) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.SetLastWriteTimeUtc(saved.FilePath, stamp) |
| 107 | await | 비동기 완료를 기다립니다: await Reject(() => f.Backend.EnsureCurrentAsync(source, default)) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => f.Backend.EnsureCurrentAsync(source, default)) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.EnsureCurrentAsync(source, default) |
| 108 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null, default) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 108 | local-declaration | 지역 변수를 선언합니다: var fresh = await f.Backend.LoadAsync(null, default); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: fresh = await f.Backend.LoadAsync(null, default) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Context.RevisionId != source.Context.RevisionId && fresh.Values[fresh.AppliedOffsetKeys.Single()].XUm == 4) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.AppliedOffsetKeys.Single() |
| 111 | await | 비동기 완료를 기다립니다: await Check("selection_changed_while_catalog_is_loading_is_not_published", async () => { var f = new Fixture(); f.Results.OnList = () => { f.Selected = "OTHER"; return Task.CompletedTask; }; await Reject(() => f.Backend.LoadAsync( |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("selection_changed_while_catalog_is_loading_is_not_published", async () => { var f = new Fixture(); f.Results.OnList = () => { f.Selected = "OTHER"; return Task.CompletedTask; }; await Reject(() => f.Backend.LoadAs… |
| 113 | assignment | 값을 대상에 대입합니다: f.Results.OnList = () => { f.Selected = "OTHER"; return Task.CompletedTask; } |
| 113 | assignment | 값을 대상에 대입합니다: f.Selected = "OTHER" |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 113 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 113 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 114 | await | 비동기 완료를 기다립니다: await Reject(() => f.Backend.LoadAsync(null, default)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => f.Backend.LoadAsync(null, default)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 116 | await | 비동기 완료를 기다립니다: await Check("coordinate_setting_changed_while_catalog_is_loading_is_not_published", async () => { var f = new Fixture(); f.Results.OnList = () => { f.SettingRows = f.SettingRows.Select(p => p.Key == "STAGE_SCAN_DIRECTION_Y" ? p wi |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("coordinate_setting_changed_while_catalog_is_loading_is_not_published", async () => { var f = new Fixture(); f.Results.OnList = () => { f.SettingRows = f.SettingRows.Select(p => p.Key == "STAGE_SCAN_DIRECTION_Y" ? … |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 118 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 118 | assignment | 값을 대상에 대입합니다: f.Results.OnList = () => { f.SettingRows = f.SettingRows.Select(p => p.Key == "STAGE_SCAN_DIRECTION_Y" ? p with { Value = "1" } : p).ToArray(); f.Settings.ReloadSection(EN_SETTING_TAB.Option); return Task.CompletedTask; } |
| 119 | assignment | 값을 대상에 대입합니다: f.SettingRows = f.SettingRows.Select(p => p.Key == "STAGE_SCAN_DIRECTION_Y" ? p with { Value = "1" } : p).ToArray() |
| 119 | assignment | 값을 대상에 대입합니다: Value = "1" |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SettingRows.Select(p => p.Key == "STAGE_SCAN_DIRECTION_Y" ? p with { Value = "1" } : p).ToArray() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.SettingRows.Select(p => p.Key == "STAGE_SCAN_DIRECTION_Y" ? p with { Value = "1" } : p) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Settings.ReloadSection(EN_SETTING_TAB.Option) |
| 119 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == "STAGE_SCAN_DIRECTION_Y" ? p with { Value = "1" } : p |
| 119 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 120 | await | 비동기 완료를 기다립니다: await Reject(() => f.Backend.LoadAsync(null, default)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => f.Backend.LoadAsync(null, default)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 122 | await | 비동기 완료를 기다립니다: await Check("offset_changed_while_catalog_is_loading_is_not_published", async () => { var f = new Fixture(); f.Results.OnList = async () => { await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]); |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_changed_while_catalog_is_loading_is_not_published", async () => { var f = new Fixture(); f.Results.OnList = async () => { await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true … |
| 124 | assignment | 값을 대상에 대입합니다: f.Results.OnList = async () => { await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]); } |
| 124 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 124 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA", [new(1, "A1", .002, .003) { IsDesignCoordinate = true }]) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, "A1", .002, .003) { IsDesignCoordinate = true } |
| 124 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 125 | await | 비동기 완료를 기다립니다: await Reject(() => f.Backend.LoadAsync(null, default)) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => f.Backend.LoadAsync(null, default)) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 127 | await | 비동기 완료를 기다립니다: await Check("explicit_other_recipe_result_is_rejected", async () => { var f = new Fixture(); var plan = f.Review.CreateAllPlan(f.Recipe, 11); var path = Path.Combine(f.Root, "wrong.csv"); f.Results.Files[path] = new(path, "wrong.c |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("explicit_other_recipe_result_is_rejected", async () => { var f = new Fixture(); var plan = f.Review.CreateAllPlan(f.Recipe, 11); var path = Path.Combine(f.Root, "wrong.csv"); f.Results.Files[path] = new(path, "wro… |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe, 11) |
| 129 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 129 | local-declaration | 지역 변수를 선언합니다: var plan = f.Review.CreateAllPlan(f.Recipe, 11); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: plan = f.Review.CreateAllPlan(f.Recipe, 11) |
| 130 | assignment | 값을 대상에 대입합니다: f.Results.Files[path] = new(path, "wrong.csv", "OTHER", DateTimeOffset.Now, []) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "wrong.csv") |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(path, "wrong.csv", "OTHER", DateTimeOffset.Now, []) |
| 130 | local-declaration | 지역 변수를 선언합니다: var path = Path.Combine(f.Root, "wrong.csv"); |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: path = Path.Combine(f.Root, "wrong.csv") |
| 131 | await | 비동기 완료를 기다립니다: await Reject(() => f.Backend.LoadAsync(path, default)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => f.Backend.LoadAsync(path, default)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path, default) |
| 133 | await | 비동기 완료를 기다립니다: await Check("actual_explicit_result_uses_current_recipe_geometry_without_file_readonly_gate", async () => { var f = new Fixture(); var plan = f.Review.CreateAllPlan(f.Recipe, 11); var measured = plan.Points.First(p => p.Use) with  |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_explicit_result_uses_current_recipe_geometry_without_file_readonly_gate", async () => { var f = new Fixture(); var plan = f.Review.CreateAllPlan(f.Recipe, 11); var measured = plan.Points.First(p => p.Use) w… |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe, 11) |
| 135 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 135 | local-declaration | 지역 변수를 선언합니다: var plan = f.Review.CreateAllPlan(f.Recipe, 11); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: plan = f.Review.CreateAllPlan(f.Recipe, 11) |
| 136 | assignment | 값을 대상에 대입합니다: State = EN_REVIEW_POINT_STATE.Ok |
| 136 | assignment | 값을 대상에 대입합니다: Judge = "OK" |
| 136 | assignment | 값을 대상에 대입합니다: ErrorX = .002 |
| 136 | assignment | 값을 대상에 대입합니다: ErrorY = -.003 |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First(p => p.Use) |
| 136 | local-declaration | 지역 변수를 선언합니다: var measured = plan.Points.First(p => p.Use) with { State = EN_REVIEW_POINT_STATE.Ok, Judge = "OK", ErrorX = .002, ErrorY = -.003 }; |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: measured = plan.Points.First(p => p.Use) with { State = EN_REVIEW_POINT_STATE.Ok, Judge = "OK", ErrorX = .002, ErrorY = -.003 } |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(f.Root + "/Config") |
| 137 | local-declaration | 지역 변수를 선언합니다: var actualFile = new CReviewResultFile(f.Root + "/Config"); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: actualFile = new CReviewResultFile(f.Root + "/Config") |
| 138 | assignment | 값을 대상에 대입합니다: IsStageSimulation = false |
| 138 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = false |
| 138 | await | 비동기 완료를 기다립니다: await actualFile.Save(new(plan, [measured], DateTimeOffset.Now, "G1") { IsStageSimulation = false, IsVisionSimulation = false }) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actualFile.Save(new(plan, [measured], DateTimeOffset.Now, "G1") { IsStageSimulation = false, IsVisionSimulation = false }) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(plan, [measured], DateTimeOffset.Now, "G1") { IsStageSimulation = false, IsVisionSimulation = false } |
| 139 | local-declaration | 지역 변수를 선언합니다: var path = actualFile.LastSavedPath!; |
| 139 | variable-initializer | 변수의 초기값을 지정합니다: path = actualFile.LastSavedPath! |
| 140 | assignment | 값을 대상에 대입합니다: f.Results.Files[path] = await actualFile.Load(path) |
| 140 | await | 비동기 완료를 기다립니다: await actualFile.Load(path) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actualFile.Load(path) |
| 141 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path, default) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path, default) |
| 141 | local-declaration | 지역 변수를 선언합니다: var source = await f.Backend.LoadAsync(path, default); |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: source = await f.Backend.LoadAsync(path, default) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!source.ReadOnly && source.Context.LineageValid && source.ImportedResults.Count == 1) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p => p.Source == "IMPORTED") |
| 143 | local-declaration | 지역 변수를 선언합니다: var point = source.Points.Single(p => p.Source == "IMPORTED"); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: point = source.Points.Single(p => p.Source == "IMPORTED") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(point.ErrorXUm!.Value - 2) < 1e-8 && Math.Abs(point.ErrorYUm!.Value - 3) < 1e-8) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.ErrorXUm!.Value - 2) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(point.ErrorYUm!.Value - 3) |
| 146 | await | 비동기 완료를 기다립니다: await Check("explicit_file_still_rejects_head_or_design_coordinate_mismatch", async () => { foreach(var change in new[]{"head","x","y"}) { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var p=plan.Points.First(p= |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("explicit_file_still_rejects_head_or_design_coordinate_mismatch", async () => { foreach(var change in new[]{"head","x","y"}) { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var p=plan.Points.Firs… |
| 148 | foreach | 컬렉션 요소를 순회합니다: foreach (var change in new[]{"head","x","y"}) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First(p=>p.Use) |
| 150 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 150 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 150 | local-declaration | 지역 변수를 선언합니다: var p=plan.Points.First(p=>p.Use); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: p=plan.Points.First(p=>p.Use) |
| 151 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 151 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 151 | assignment | 값을 대상에 대입합니다: ErrorX=.002 |
| 151 | assignment | 값을 대상에 대입합니다: ErrorY=-.003 |
| 151 | local-declaration | 지역 변수를 선언합니다: var measured=p with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003}; |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: measured=p with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003} |
| 152 | assignment | 값을 대상에 대입합니다: IsStageSimulation=false |
| 152 | assignment | 값을 대상에 대입합니다: IsVisionSimulation=false |
| 152 | await | 비동기 완료를 기다립니다: await actual.Save(new(plan,[measured],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=false,IsVisionSimulation=false}) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(f.Root+"/Config") |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Save(new(plan,[measured],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=false,IsVisionSimulation=false}) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(plan,[measured],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=false,IsVisionSimulation=false} |
| 152 | local-declaration | 지역 변수를 선언합니다: var actual=new CReviewResultFile(f.Root+"/Config"); |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: actual=new CReviewResultFile(f.Root+"/Config") |
| 153 | await | 비동기 완료를 기다립니다: await actual.Load(actual.LastSavedPath!) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Load(actual.LastSavedPath!) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Single() |
| 153 | local-declaration | 지역 변수를 선언합니다: var file=await actual.Load(actual.LastSavedPath!); |
| 153 | local-declaration | 지역 변수를 선언합니다: var row=file.Rows.Single(); |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: file=await actual.Load(actual.LastSavedPath!) |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: row=file.Rows.Single() |
| 154 | assignment | 값을 대상에 대입합니다: row=change switch{"head"=>row with{HeadNo=row.HeadNo+1},"x"=>row with{DesignX=row.DesignX+.1},_=>row with{DesignY=row.DesignY+.1}} |
| 154 | assignment | 값을 대상에 대입합니다: HeadNo=row.HeadNo+1 |
| 154 | assignment | 값을 대상에 대입합니다: DesignX=row.DesignX+.1 |
| 154 | assignment | 값을 대상에 대입합니다: DesignY=row.DesignY+.1 |
| 154 | switch-expression | 값별 결과식을 선택합니다: change switch{"head"=>row with{HeadNo=row.HeadNo+1},"x"=>row with{DesignX=row.DesignX+.1},_=>row with{DesignY=row.DesignY+.1}} |
| 155 | assignment | 값을 대상에 대입합니다: f.Results.Files[file.FilePath]=file with{Rows=[row]} |
| 155 | assignment | 값을 대상에 대입합니다: Rows=[row] |
| 155 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.LoadAsync(file.FilePath,default)) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.LoadAsync(file.FilePath,default)) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(file.FilePath,default) |
| 158 | await | 비동기 완료를 기다립니다: await Check("explicit_file_still_rejects_unmatched_shot_and_out_of_range_beam", async () => { foreach(var change in new[]{"shot","beam"}) { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var p=plan.Points.First(p |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("explicit_file_still_rejects_unmatched_shot_and_out_of_range_beam", async () => { foreach(var change in new[]{"shot","beam"}) { var f=new Fixture();var plan=f.Review.CreateAllPlan(f.Recipe,11);var p=plan.Points.Fir… |
| 160 | foreach | 컬렉션 요소를 순회합니다: foreach (var change in new[]{"shot","beam"}) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First(p=>p.Use) |
| 162 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 162 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 162 | local-declaration | 지역 변수를 선언합니다: var p=plan.Points.First(p=>p.Use); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: p=plan.Points.First(p=>p.Use) |
| 163 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 163 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 163 | assignment | 값을 대상에 대입합니다: IsStageSimulation=false |
| 163 | assignment | 값을 대상에 대입합니다: IsVisionSimulation=false |
| 163 | await | 비동기 완료를 기다립니다: await actual.Save(new(plan,[p with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK"}],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=false,IsVisionSimulation=false}) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(f.Root+"/Config") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Save(new(plan,[p with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK"}],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=false,IsVisionSimulation=false}) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(plan,[p with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK"}],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=false,IsVisionSimulation=false} |
| 163 | local-declaration | 지역 변수를 선언합니다: var actual=new CReviewResultFile(f.Root+"/Config"); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: actual=new CReviewResultFile(f.Root+"/Config") |
| 164 | await | 비동기 완료를 기다립니다: await actual.Load(actual.LastSavedPath!) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Load(actual.LastSavedPath!) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Rows.Single() |
| 164 | local-declaration | 지역 변수를 선언합니다: var file=await actual.Load(actual.LastSavedPath!); |
| 164 | local-declaration | 지역 변수를 선언합니다: var row=file.Rows.Single(); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: file=await actual.Load(actual.LastSavedPath!) |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: row=file.Rows.Single() |
| 165 | assignment | 값을 대상에 대입합니다: row=change=="shot"?row with{ShotName="NO-SUCH-SHOT"}:row with{BeamNo=17} |
| 165 | assignment | 값을 대상에 대입합니다: ShotName="NO-SUCH-SHOT" |
| 165 | assignment | 값을 대상에 대입합니다: BeamNo=17 |
| 165 | conditional-expression | 조건에 따라 결과식을 선택합니다: change=="shot"?row with{ShotName="NO-SUCH-SHOT"}:row with{BeamNo=17} |
| 166 | assignment | 값을 대상에 대입합니다: f.Results.Files[file.FilePath]=file with{Rows=[row]} |
| 166 | assignment | 값을 대상에 대입합니다: Rows=[row] |
| 166 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.LoadAsync(file.FilePath,default)) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.LoadAsync(file.FilePath,default)) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(file.FilePath,default) |
| 169 | await | 비동기 완료를 기다립니다: await Check("actual_loader_adopts_edited_and_manual_file_values_without_inventing_original_raw", async () => { foreach(var kind in new[]{"MEASURED","EDITED","MANUAL"}) { var(f,path)=await ExplicitFile(kind);var source=await f.Back |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_loader_adopts_edited_and_manual_file_values_without_inventing_original_raw", async () => { foreach(var kind in new[]{"MEASURED","EDITED","MANUAL"}) { var(f,path)=await ExplicitFile(kind);var source=await f.… |
| 171 | foreach | 컬렉션 요소를 순회합니다: foreach (var kind in new[]{"MEASURED","EDITED","MANUAL"}) |
| 173 | assignment | 값을 대상에 대입합니다: var(f,path)=await ExplicitFile(kind) |
| 173 | await | 비동기 완료를 기다립니다: await ExplicitFile(kind) |
| 173 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExplicitFile(kind) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p=>p.Source=="IMPORTED") |
| 173 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(path,default); |
| 173 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.Single(p=>p.Source=="IMPORTED"); |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(path,default) |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.Single(p=>p.Source=="IMPORTED") |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(point.AdoptedFileMeasurement is not null && point.IsDirectMeasurement && (point.OriginalMeasurement is not null)==(kind=="MEASURED")) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate([point.Key]) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.ValidateCandidate(false).Ok) |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ValidateCandidate(false) |
| 175 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CreateApplySnapshot(false) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(write.Rows.Single().MeasurementToken.Length>0 && write.ConsumedMeasurements.ContainsKey(point.Key)) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: write.Rows.Single() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: write.ConsumedMeasurements.ContainsKey(point.Key) |
| 176 | local-declaration | 지역 변수를 선언합니다: var write=engine.CreateApplySnapshot(false); |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: write=engine.CreateApplySnapshot(false) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CommitApplied(write,"SYNTHETIC-COMMIT","Pure engine commit only; no device Backend Save called") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.GetPoint(point.Key).OriginalMeasurement==point.OriginalMeasurement && engine.WasConsumed(point.Key,write.ConsumedMeasurements[point.Key])) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(point.Key) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.WasConsumed(point.Key,write.ConsumedMeasurements[point.Key]) |
| 181 | await | 비동기 완료를 기다립니다: await Check("fresh_native_measurement_clears_adopted_file_receipt", async () => { var(f,path)=await ExplicitFile("EDITED");var source=await f.Backend.LoadAsync(path,default);var point=source.Points.Single(p=>p.Source=="IMPORTED"); |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_native_measurement_clears_adopted_file_receipt", async () => { var(f,path)=await ExplicitFile("EDITED");var source=await f.Backend.LoadAsync(path,default);var point=source.Points.Single(p=>p.Source=="IMPORTE… |
| 183 | assignment | 값을 대상에 대입합니다: var(f,path)=await ExplicitFile("EDITED") |
| 183 | await | 비동기 완료를 기다립니다: await ExplicitFile("EDITED") |
| 183 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExplicitFile("EDITED") |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p=>p.Source=="IMPORTED") |
| 183 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(path,default); |
| 183 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.Single(p=>p.Source=="IMPORTED"); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(path,default) |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.Single(p=>p.Source=="IMPORTED") |
| 184 | assignment | 값을 대상에 대입합니다: RawData="Synthetic native response" |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT("OK",1.25,-.5,"SYNTHETIC-NEW-NATIVE",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic native response"} |
| 184 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 184 | local-declaration | 지역 변수를 선언합니다: var fresh=new ST_MANUAL_MEASUREMENT("OK",1.25,-.5,"SYNTHETIC-NEW-NATIVE",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic native response"}; |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new ST_MANUAL_MEASUREMENT("OK",1.25,-.5,"SYNTHETIC-NEW-NATIVE",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic native response"} |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.RecordMeasurement(point.Key,fresh) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(point.Key) |
| 185 | local-declaration | 지역 변수를 선언합니다: var current=engine.GetPoint(point.Key); |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: current=engine.GetPoint(point.Key) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(current.Source=="MEASURED"&&current.AdoptedFileMeasurement is null&&current.OriginalMeasurement==fresh) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate([point.Key]) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.ValidateCandidate(false).Ok) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ValidateCandidate(false) |
| 189 | await | 비동기 완료를 기다립니다: await Check("mode_mismatched_file_is_navigable_but_cannot_promote_simulation_values_to_correction", async () => { var(f,path)=await ExplicitFile("MEASURED",simulation:true);var source=await f.Backend.LoadAsync(path,default);var po |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("mode_mismatched_file_is_navigable_but_cannot_promote_simulation_values_to_correction", async () => { var(f,path)=await ExplicitFile("MEASURED",simulation:true);var source=await f.Backend.LoadAsync(path,default);va… |
| 191 | assignment | 값을 대상에 대입합니다: var(f,path)=await ExplicitFile("MEASURED",simulation:true) |
| 191 | await | 비동기 완료를 기다립니다: await ExplicitFile("MEASURED",simulation:true) |
| 191 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExplicitFile("MEASURED",simulation:true) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p=>p.Source=="IMPORTED") |
| 191 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(path,default); |
| 191 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.Single(p=>p.Source=="IMPORTED"); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(path,default) |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.Single(p=>p.Source=="IMPORTED") |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!source.ReadOnly&&source.Context.LineageValid&&point.AdoptedFileMeasurement is null&&point.OriginalMeasurement is not null&&point.ErrorXUm.HasValue) |
| 193 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>engine.BuildDirectCandidate([point.Key]))) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>engine.BuildDirectCandidate([point.Key]))) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>engine.BuildDirectCandidate([point.Key])) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate([point.Key]) |
| 193 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 194 | assignment | 값을 대상에 대입합니다: RawData="Synthetic current-mode response" |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_MEASUREMENT("OK",1,-1,"SYNTHETIC-REAL-MODE-REMEASURE",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic current-mode response"} |
| 194 | local-declaration | 지역 변수를 선언합니다: var fresh=new ST_MANUAL_MEASUREMENT("OK",1,-1,"SYNTHETIC-REAL-MODE-REMEASURE",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic current-mode response"}; |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new ST_MANUAL_MEASUREMENT("OK",1,-1,"SYNTHETIC-REAL-MODE-REMEASURE",source.Context.RecipeId,source.Context.RunId,source.Context.CoordinateSignature){RawData="Synthetic current-mode response"} |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.RecordMeasurement(point.Key,fresh) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate([point.Key]) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.ValidateCandidate(false).Ok) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ValidateCandidate(false) |
| 197 | await | 비동기 완료를 기다립니다: await Check("automatic_import_without_adoption_receipt_is_not_promoted_to_correction_anchor", async () => { var(f,path)=await ExplicitFile("MEASURED");var source=await f.Backend.LoadAsync(path,default);var point=source.Points.Sing |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("automatic_import_without_adoption_receipt_is_not_promoted_to_correction_anchor", async () => { var(f,path)=await ExplicitFile("MEASURED");var source=await f.Backend.LoadAsync(path,default);var point=source.Points.… |
| 199 | assignment | 값을 대상에 대입합니다: var(f,path)=await ExplicitFile("MEASURED") |
| 199 | await | 비동기 완료를 기다립니다: await ExplicitFile("MEASURED") |
| 199 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExplicitFile("MEASURED") |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p=>p.Source=="IMPORTED") |
| 199 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(path,default); |
| 199 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.Single(p=>p.Source=="IMPORTED"); |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(path,default) |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.Single(p=>p.Source=="IMPORTED") |
| 200 | assignment | 값을 대상에 대입합니다: Points=source.Points.Select(p=>p with{AdoptedFileMeasurement=null}).ToArray() |
| 200 | assignment | 값을 대상에 대입합니다: AdoptedFileMeasurement=null |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with{AdoptedFileMeasurement=null}).ToArray() |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Select(p=>p with{AdoptedFileMeasurement=null}) |
| 200 | local-declaration | 지역 변수를 선언합니다: var automatic=source with{Points=source.Points.Select(p=>p with{AdoptedFileMeasurement=null}).ToArray()}; |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: automatic=source with{Points=source.Points.Select(p=>p with{AdoptedFileMeasurement=null}).ToArray()} |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(automatic) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!engine.GetPoint(point.Key).IsDirectMeasurement) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.GetPoint(point.Key) |
| 201 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(automatic); |
| 201 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(automatic) |
| 202 | await | 비동기 완료를 기다립니다: await Reject(()=>Task.Run(()=>engine.BuildDirectCandidate([point.Key]))) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>Task.Run(()=>engine.BuildDirectCandidate([point.Key]))) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(()=>engine.BuildDirectCandidate([point.Key])) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate([point.Key]) |
| 204 | await | 비동기 완료를 기다립니다: await Check("actual_committed_receipt_blocks_same_explicit_file_after_offset_revision_change", async () => { var(f,path)=await ExplicitFile("MEASURED");var source=await f.Backend.LoadAsync(path,default);var point=source.Points.Sin |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_committed_receipt_blocks_same_explicit_file_after_offset_revision_change", async () => { var(f,path)=await ExplicitFile("MEASURED");var source=await f.Backend.LoadAsync(path,default);var point=source.Points… |
| 206 | assignment | 값을 대상에 대입합니다: var(f,path)=await ExplicitFile("MEASURED") |
| 206 | await | 비동기 완료를 기다립니다: await ExplicitFile("MEASURED") |
| 206 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExplicitFile("MEASURED") |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Single(p=>p.Source=="IMPORTED") |
| 206 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(path,default); |
| 206 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.Single(p=>p.Source=="IMPORTED"); |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(path,default) |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.Single(p=>p.Source=="IMPORTED") |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.BuildDirectCandidate([point.Key]) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(engine.ValidateCandidate(false).Ok) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.ValidateCandidate(false) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.CreateApplySnapshot(false) |
| 207 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 207 | local-declaration | 지역 변수를 선언합니다: var write=engine.CreateApplySnapshot(false); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: write=engine.CreateApplySnapshot(false) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(source.Context.RunId)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(source.Context.RunId) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(dir) |
| 208 | local-declaration | 지역 변수를 선언합니다: var token=write.ConsumedMeasurements[point.Key]; |
| 208 | local-declaration | 지역 변수를 선언합니다: var dir=Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(source.Context.RunId)); |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: token=write.ConsumedMeasurements[point.Key] |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: dir=Path.Combine(f.Backend.StateDirectory,"ApplySources",CManualInspectionBackend.Digest(source.Context.RunId)) |
| 209 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(sourcePath,"{\"synthetic\":true}") |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(dir,"synthetic-file-application.json") |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(sourcePath,"{\"synthetic\":true}") |
| 209 | local-declaration | 지역 변수를 선언합니다: var sourcePath=Path.Combine(dir,"synthetic-file-application.json"); |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: sourcePath=Path.Combine(dir,"synthetic-file-application.json") |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 210 | local-declaration | 지역 변수를 선언합니다: var target=f.Review.CreateAllPlan(f.Recipe,11).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: target=f.Review.CreateAllPlan(f.Recipe,11).Points.Single(p=>p.CellNo==point.CellNo&&p.ShotNo==point.ShotNo) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.ToFile(point,target.PixelCountX,write.ValuesByPointKey[point.Key]) |
| 211 | local-declaration | 지역 변수를 선언합니다: var row=CManualInspectionCoordinateBridge.ToFile(point,target.PixelCountX,write.ValuesByPointKey[point.Key]); |
| 211 | variable-initializer | 변수의 초기값을 지정합니다: row=CManualInspectionCoordinateBridge.ToFile(point,target.PixelCountX,write.ValuesByPointKey[point.Key]) |
| 212 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNewFromSource("QA",[row],sourcePath,false) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNewFromSource("QA",[row],sourcePath,false) |
| 213 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(Path.Combine(dir,"point-qa-explicit.json"),JsonSerializer.Serialize(new{SourcePath=sourcePath,BaseRevision=source.Context.RevisionId,RunId=source.Context.RunId,PointKey=point.Key,MeasurementT |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(Path.Combine(dir,"point-qa-explicit.json"),JsonSerializer.Serialize(new{SourcePath=sourcePath,BaseRevision=source.Context.RevisionId,RunId=source.Context.RunId,PointKey=point.Key,Measurem… |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(dir,"point-qa-explicit.json") |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{SourcePath=sourcePath,BaseRevision=source.Context.RevisionId,RunId=source.Context.RunId,PointKey=point.Key,MeasurementToken=token}) |
| 214 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(path,default) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(path,default) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(reopened.Context.RevisionId!=source.Context.RevisionId&&f.Backend.ConsumedMeasurements.Any(p=>p.Key==point.Key&&p.Value==token)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ConsumedMeasurements.Any(p=>p.Key==point.Key&&p.Value==token) |
| 214 | local-declaration | 지역 변수를 선언합니다: var reopened=await f.Backend.LoadAsync(path,default); |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: reopened=await f.Backend.LoadAsync(path,default) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(reopened) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.SeedConsumedMeasurements(f.Backend.ConsumedMeasurements) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.BuildDirectCandidate([point.Key]) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!next.ValidateCandidate(false).Ok) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ValidateCandidate(false) |
| 215 | local-declaration | 지역 변수를 선언합니다: var next=Engine(reopened); |
| 215 | variable-initializer | 변수의 초기값을 지정합니다: next=Engine(reopened) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.Candidate!.Rows.Single().MeasurementToken==token) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.Candidate!.Rows.Single() |
| 218 | await | 비동기 완료를 기다립니다: await Check("actual_loader_publishes_recipe_cell_boundary_and_glass_dimensions", async () => { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default); True(source.CellLayouts.Count==1&&source.CellLayouts[0].CellNo= |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_loader_publishes_recipe_cell_boundary_and_glass_dimensions", async () => { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default); True(source.CellLayouts.Count==1&&source.CellLayouts[0].Cel… |
| 220 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 220 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 220 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(source.CellLayouts.Count==1&&source.CellLayouts[0].CellNo==1&&source.CellLayouts[0].BoundaryMm.Count==4) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(source.CellLayouts.SelectMany(c=>c.BoundaryMm).All(v=>double.IsFinite(v.Xmm)&&double.IsFinite(v.Ymm))&&source.GlassWidthMm==100&&source.GlassHeightMm==200) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.CellLayouts.SelectMany(c=>c.BoundaryMm).All(v=>double.IsFinite(v.Xmm)&&double.IsFinite(v.Ymm)) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.CellLayouts.SelectMany(c=>c.BoundaryMm) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(v.Xmm) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(v.Ymm) |
| 224 | await | 비동기 완료를 기다립니다: await Check("display_beam_slots_validate_duplicate_and_out_of_range_keys", async () => { var f = new Fixture(); var source = await f.Backend.LoadAsync(null, default); var key = source.Points.First().Key; await Reject(() => f.Backe |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("display_beam_slots_validate_duplicate_and_out_of_range_keys", async () => { var f = new Fixture(); var source = await f.Backend.LoadAsync(null, default); var key = source.Points.First().Key; await Reject(() => f.B… |
| 226 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null, default) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First() |
| 226 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 226 | local-declaration | 지역 변수를 선언합니다: var source = await f.Backend.LoadAsync(null, default); |
| 226 | local-declaration | 지역 변수를 선언합니다: var key = source.Points.First().Key; |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: source = await f.Backend.LoadAsync(null, default) |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: key = source.Points.First().Key |
| 227 | await | 비동기 완료를 기다립니다: await Reject(() => f.Backend.LoadAsync(null, default, [key, key])) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => f.Backend.LoadAsync(null, default, [key, key])) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default, [key, key]) |
| 228 | await | 비동기 완료를 기다립니다: await Reject(() => f.Backend.LoadAsync(null, default, [key[..(key.LastIndexOf('/') + 1)] + "B17"])) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => f.Backend.LoadAsync(null, default, [key[..(key.LastIndexOf('/') + 1)] + "B17"])) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default, [key[..(key.LastIndexOf('/') + 1)] + "B17"]) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.LastIndexOf('/') |
| 229 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null, default, [key]) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default, [key]) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(subset.Points.Count == 1 && subset.Points[0].Key == key) |
| 229 | local-declaration | 지역 변수를 선언합니다: var subset = await f.Backend.LoadAsync(null, default, [key]); |
| 229 | variable-initializer | 변수의 초기값을 지정합니다: subset = await f.Backend.LoadAsync(null, default, [key]) |
| 231 | await | 비동기 완료를 기다립니다: await Check("unknown_glass_does_not_auto_merge_unrelated_result_catalog", async () => { var f = new Fixture(); var p = f.Review.CreateAllPlan(f.Recipe, 11).Points.First(p => p.Use); var file = new CReviewResultFile(f.Root + "/Conf |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unknown_glass_does_not_auto_merge_unrelated_result_catalog", async () => { var f = new Fixture(); var p = f.Review.CreateAllPlan(f.Recipe, 11).Points.First(p => p.Use); var file = new CReviewResultFile(f.Root + "/… |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe, 11).Points.First(p => p.Use) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe, 11) |
| 233 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 233 | local-declaration | 지역 변수를 선언합니다: var p = f.Review.CreateAllPlan(f.Recipe, 11).Points.First(p => p.Use); |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: p = f.Review.CreateAllPlan(f.Recipe, 11).Points.First(p => p.Use) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(f.Root + "/Config") |
| 234 | local-declaration | 지역 변수를 선언합니다: var file = new CReviewResultFile(f.Root + "/Config"); |
| 234 | variable-initializer | 변수의 초기값을 지정합니다: file = new CReviewResultFile(f.Root + "/Config") |
| 235 | assignment | 값을 대상에 대입합니다: Judge = "OK" |
| 235 | assignment | 값을 대상에 대입합니다: State = EN_REVIEW_POINT_STATE.Ok |
| 235 | assignment | 값을 대상에 대입합니다: IsStageSimulation = false |
| 235 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = false |
| 235 | await | 비동기 완료를 기다립니다: await file.Save(new(f.Review.CreateAllPlan(f.Recipe, 11), [p with { Judge = "OK", State = EN_REVIEW_POINT_STATE.Ok }], DateTimeOffset.Now, "G1") { IsStageSimulation = false, IsVisionSimulation = false }) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Save(new(f.Review.CreateAllPlan(f.Recipe, 11), [p with { Judge = "OK", State = EN_REVIEW_POINT_STATE.Ok }], DateTimeOffset.Now, "G1") { IsStageSimulation = false, IsVisionSimulation = false }) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(f.Review.CreateAllPlan(f.Recipe, 11), [p with { Judge = "OK", State = EN_REVIEW_POINT_STATE.Ok }], DateTimeOffset.Now, "G1") { IsStageSimulation = false, IsVisionSimulation = false } |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe, 11) |
| 236 | assignment | 값을 대상에 대입합니다: f.Results.Catalog = await file.ListCorrectionResults() |
| 236 | await | 비동기 완료를 기다립니다: await file.ListCorrectionResults() |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.ListCorrectionResults() |
| 237 | assignment | 값을 대상에 대입합니다: f.Results.Files[file.LastSavedPath!] = await file.Load(file.LastSavedPath!) |
| 237 | await | 비동기 완료를 기다립니다: await file.Load(file.LastSavedPath!) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Load(file.LastSavedPath!) |
| 238 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null, default) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 238 | local-declaration | 지역 변수를 선언합니다: var source = await f.Backend.LoadAsync(null, default); |
| 238 | variable-initializer | 변수의 초기값을 지정합니다: source = await f.Backend.LoadAsync(null, default) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(source.RecentResults.Count == 1 && source.ImportedResults.Count == 0 && source.Points.All(p => p.Source != "IMPORTED")) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.All(p => p.Source != "IMPORTED") |
| 241 | await | 비동기 완료를 기다립니다: await Check("backend_guard_fails_without_device_manager", async () => { var f = new Fixture(); await f.Backend.LoadAsync(null, default); await Reject(() => Task.Run(f.Backend.GuardOperation)); }) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("backend_guard_fails_without_device_manager", async () => { var f = new Fixture(); await f.Backend.LoadAsync(null, default); await Reject(() => Task.Run(f.Backend.GuardOperation)); }) |
| 243 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null, default) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null, default) |
| 243 | local-declaration | 지역 변수를 선언합니다: var f = new Fixture(); |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: f = new Fixture() |
| 244 | await | 비동기 완료를 기다립니다: await Reject(() => Task.Run(f.Backend.GuardOperation)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(() => Task.Run(f.Backend.GuardOperation)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(f.Backend.GuardOperation) |
| 246 | await | 비동기 완료를 기다립니다: await Check("fresh_native_model_without_offset_csv_preserves_geometry_and_allows_measurement_preview",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default); var target=source.Points.First(p=>!p.Masked) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_native_model_without_offset_csv_preserves_geometry_and_allows_measurement_preview",async()=> { var f=new Fixture();var source=await f.Backend.LoadAsync(null,default); var target=source.Points.First(p=>!p.Mas… |
| 248 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 248 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 248 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p=>!p.Masked) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 249 | local-declaration | 지역 변수를 선언합니다: var target=source.Points.First(p=>!p.Masked); |
| 249 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: target=source.Points.First(p=>!p.Masked) |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!source.ReadOnly&&source.Context.LineageValid&&source.AppliedOffsetKeys.Count==0 &&source.Points.All(p=>p.IsMeasurementOffsetInitialized&&p.Judge=="UNMEASURED"&&p.ErrorXUm is null&&p.ErrorYUm is null) &&source.Value… |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.All(p=>p.IsMeasurementOffsetInitialized&&p.Judge=="UNMEASURED"&&p.ErrorXUm is null&&p.ErrorYUm is null) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Values.Values.All(value=>value==ST_MANUAL_OFFSET.Zero) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[target.Key]) |
| 253 | local-declaration | 지역 변수를 선언합니다: var preview=engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[target.Key]); |
| 253 | variable-initializer | 변수의 초기값을 지정합니다: preview=engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[target.Key]) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(preview.Keys.SequenceEqual([target.Key])&&preview.ExcludedMaskedKeys.Count==0) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.SequenceEqual([target.Key]) |
| 256 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ExecutePointAsync(source,target.Key,EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default)) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ExecutePointAsync(source,target.Key,EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default)) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExecutePointAsync(source,target.Key,EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default) |
| 257 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).Rows.Count==0) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 259 | await | 비동기 완료를 기다립니다: await Check("saved_native_init_does_not_mask_targets_or_disable_new_measurement_preview",async()=> { var f=new Fixture();var before=await f.Backend.LoadAsync(null,default); var plan=f.Review.CreateAllPlan(f.Recipe,11); await f.Off |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("saved_native_init_does_not_mask_targets_or_disable_new_measurement_preview",async()=> { var f=new Fixture();var before=await f.Backend.LoadAsync(null,default); var plan=f.Review.CreateAllPlan(f.Recipe,11); await f… |
| 261 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 261 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 261 | local-declaration | 지역 변수를 선언합니다: var before=await f.Backend.LoadAsync(null,default); |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 261 | variable-initializer | 변수의 초기값을 지정합니다: before=await f.Backend.LoadAsync(null,default) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 262 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(p=>p.HeadNo>0) |
| 263 | await | 비동기 완료를 기다립니다: await f.Offsets.SaveNew("QA",plan.Points.Where(p=>p.HeadNo>0).Select(p=> new ST_REVIEW_OFFSET_ROW(p.CellNo,CReviewShotNameFormatter.ToMatrixName(p.ShotNo,p.PixelCountX),0,0) { IsDesignCoordinate=true,IsMeasurementOffsetInitialized |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.SaveNew("QA",plan.Points.Where(p=>p.HeadNo>0).Select(p=> new ST_REVIEW_OFFSET_ROW(p.CellNo,CReviewShotNameFormatter.ToMatrixName(p.ShotNo,p.PixelCountX),0,0) { IsDesignCoordinate=true,IsMeasurementOffsetInitial… |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(p=>p.HeadNo>0).Select(p=> new ST_REVIEW_OFFSET_ROW(p.CellNo,CReviewShotNameFormatter.ToMatrixName(p.ShotNo,p.PixelCountX),0,0) { IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true }).ToArray() |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.Where(p=>p.HeadNo>0).Select(p=> new ST_REVIEW_OFFSET_ROW(p.CellNo,CReviewShotNameFormatter.ToMatrixName(p.ShotNo,p.PixelCountX),0,0) { IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true }) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(p.ShotNo,p.PixelCountX) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(p.CellNo,CReviewShotNameFormatter.ToMatrixName(p.ShotNo,p.PixelCountX),0,0) { IsDesignCoordinate=true,IsMeasurementOffsetInitialized=true } |
| 265 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate=true |
| 265 | assignment | 값을 대상에 대입합니다: IsMeasurementOffsetInitialized=true |
| 266 | await | 비동기 완료를 기다립니다: await f.Backend.LoadAsync(null,default) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.LoadAsync(null,default) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Engine(source) |
| 266 | local-declaration | 지역 변수를 선언합니다: var source=await f.Backend.LoadAsync(null,default); |
| 266 | local-declaration | 지역 변수를 선언합니다: var engine=Engine(source); |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: source=await f.Backend.LoadAsync(null,default) |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: engine=Engine(source) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: before.Points.ToDictionary(p=>p.Key,p=>(p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked)) |
| 267 | local-declaration | 지역 변수를 선언합니다: var geometry=before.Points.ToDictionary(p=>p.Key,p=>(p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked)); |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: geometry=before.Points.ToDictionary(p=>p.Key,p=>(p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked)) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!source.ReadOnly&&source.Context.LineageValid&&source.Points.All(p=>p.IsMeasurementOffsetInitialized &&geometry[p.Key]==(p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked))) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.All(p=>p.IsMeasurementOffsetInitialized &&geometry[p.Key]==(p.CellNo,p.HeadNo,p.ShotNo,p.BeamNo,p.XMm,p.YMm,p.Masked)) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).Select(p=>p.Key).ToArray() |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked).Select(p=>p.Key) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.Where(p=>!p.Masked) |
| 270 | local-declaration | 지역 변수를 선언합니다: var targets=source.Points.Where(p=>!p.Masked).Select(p=>p.Key).ToArray(); |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: targets=source.Points.Where(p=>!p.Masked).Select(p=>p.Key).ToArray() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(targets.Length>0&&engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,targets).Keys.SequenceEqual(targets)) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,targets).Keys.SequenceEqual(targets) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,targets) |
| 272 | await | 비동기 완료를 기다립니다: await Reject(()=>f.Backend.ExecutePointAsync(source,targets[0],EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default)) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reject(()=>f.Backend.ExecutePointAsync(source,targets[0],EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default)) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Backend.ExecutePointAsync(source,targets[0],EN_MANUAL_OPERATION_KIND.MoveMeasure,_=>{},default) |
| 273 | await | 비동기 완료를 기다립니다: await f.Offsets.LoadLatest("QA") |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Offsets.LoadLatest("QA")).Rows.All(row=>row.IsMeasurementOffsetInitialized)) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (await f.Offsets.LoadLatest("QA")).Rows.All(row=>row.IsMeasurementOffsetInitialized) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Offsets.LoadLatest("QA") |
| 275 | await | 비동기 완료를 기다립니다: await RunPortableOffsetChecks() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunPortableOffsetChecks() |
| 276 | await | 비동기 완료를 기다립니다: await RunMeasurementStateChecks() |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMeasurementStateChecks() |
| 277 | await | 비동기 완료를 기다립니다: await RunBulkHistoryChecks() |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkHistoryChecks() |
| 278 | await | 비동기 완료를 기다립니다: await RunRepresentativeChecks() |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRepresentativeChecks() |
| 279 | await | 비동기 완료를 기다립니다: await RunNativeFirstLoadChecks() |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunNativeFirstLoadChecks() |
| 280 | await | 비동기 완료를 기다립니다: await RunMonitorDisplayChecks() |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMonitorDisplayChecks() |
| 281 | await | 비동기 완료를 기다립니다: await RunMonitorShotDetailChecks() |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMonitorShotDetailChecks() |
| 282 | await | 비동기 완료를 기다립니다: await RunRecipeDisplayChecks() |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRecipeDisplayChecks() |
| 283 | await | 비동기 완료를 기다립니다: await MasterCompatibilityCases() |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MasterCompatibilityCases() |
| 284 | await | 비동기 완료를 기다립니다: await RunFinalOffsetParityChecks() |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunFinalOffsetParityChecks() |
| 285 | await | 비동기 완료를 기다립니다: await RunFinalOffsetSnapshotChecks() |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunFinalOffsetSnapshotChecks() |
| 286 | await | 비동기 완료를 기다립니다: await RunRepresentativeApplyCsvChecks() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRepresentativeApplyCsvChecks() |
| 287 | await | 비동기 완료를 기다립니다: await RunBulkFinalConsistencyCsvChecks() |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkFinalConsistencyCsvChecks() |
| 288 | await | 비동기 완료를 기다립니다: await RunCellCsvWorkflowCsvChecks() |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCellCsvWorkflowCsvChecks() |
| 289 | await | 비동기 완료를 기다립니다: await RunOffsetCsvTransferChecks() |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunOffsetCsvTransferChecks() |
| 290 | await | 비동기 완료를 기다립니다: await RunReplacementWorkflowCsvChecks() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunReplacementWorkflowCsvChecks() |
| 291 | await | 비동기 완료를 기다립니다: await RunMonitorFinalConsistencyChecks() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMonitorFinalConsistencyChecks() |
| 292 | await | 비동기 완료를 기다립니다: await RunNativeIoSchedulingChecks() |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunNativeIoSchedulingChecks() |
| 293 | await | 비동기 완료를 기다립니다: await RunCurrentPositionMatchChecks() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCurrentPositionMatchChecks() |
| 294 | await | 비동기 완료를 기다립니다: await RunInitMeasureMonitorChecks() |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunInitMeasureMonitorChecks() |
| 295 | await | 비동기 완료를 기다립니다: await Check("vendor_assemblies_never_loaded", () => { True(!AppDomain.CurrentDomain.GetAssemblies().Any(a => new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib" }.Any(n => (a.GetName().Name ?? "") |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("vendor_assemblies_never_loaded", () => { True(!AppDomain.CurrentDomain.GetAssemblies().Any(a => new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib" }.Any(n => (a.GetName().Name ??… |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!AppDomain.CurrentDomain.GetAssemblies().Any(a => new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib" }.Any(n => (a.GetName().Name ?? "").Contains(n, StringComparison.OrdinalIgnoreC… |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies().Any(a => new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib" }.Any(n => (a.GetName().Name ?? "").Contains(n, StringComparison.OrdinalIgnoreCase))) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies() |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib" }.Any(n => (a.GetName().Name ?? "").Contains(n, StringComparison.OrdinalIgnoreCase)) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (a.GetName().Name ?? "").Contains(n, StringComparison.OrdinalIgnoreCase) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.GetName() |
| 297 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 299 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length == 2 && args[0] == "--report" ? args[1] : "backend-read-results.json" |
| 299 | local-declaration | 지역 변수를 선언합니다: var output = args.Length == 2 && args[0] == "--report" ? args[1] : "backend-read-results.json"; |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: output = args.Length == 2 && args[0] == "--report" ? args[1] : "backend-read-results.json" |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(output))!) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(output)) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(output) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{typeof(CManualInspectionBackend).Assembly,typeof(CManualInspectionWorkspace).Assembly}.Distinct() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{typeof(CManualInspectionBackend).Assembly,typeof(CManualInspectionWorkspace).Assembly}.Distinct() .ToDictionary(a=>a.GetName().Name!,a=>new{path=a.Location,sha256=Convert.ToHexString(System.Security.Cryptography.SH… |
| 301 | local-declaration | 지역 변수를 선언합니다: var productionAssemblies=new[]{typeof(CManualInspectionBackend).Assembly,typeof(CManualInspectionWorkspace).Assembly}.Distinct() .ToDictionary(a=>a.GetName().Name!,a=>new{path=a.Location,sha256=Convert.ToHexString(System.Security. |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: productionAssemblies=new[]{typeof(CManualInspectionBackend).Assembly,typeof(CManualInspectionWorkspace).Assembly}.Distinct() .ToDictionary(a=>a.GetName().Name!,a=>new{path=a.Location,sha256=Convert.ToHexString(System.Security.Cryp |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.GetName() |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(System.IO.File.ReadAllBytes(a.Location))).ToLowerInvariant() |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(System.Security.Cryptography.SHA256.HashData(System.IO.File.ReadAllBytes(a.Location))) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Security.Cryptography.SHA256.HashData(System.IO.File.ReadAllBytes(a.Location)) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(a.Location) |
| 303 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(output, JsonSerializer.Serialize(new { passed = Failures == 0, count = Checks.Count, failed = Failures, tests = Checks, productionAssemblies, scope = "Actual UI production adapter + actual pu |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(output, JsonSerializer.Serialize(new { passed = Failures == 0, count = Checks.Count, failed = Failures, tests = Checks, productionAssemblies, scope = "Actual UI production adapter + actua… |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { passed = Failures == 0, count = Checks.Count, failed = Failures, tests = Checks, productionAssemblies, scope = "Actual UI production adapter + actual pure Review/Recipe/Setting managers, pa… |
| 305 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 306 | conditional-expression | 조건에 따라 결과식을 선택합니다: Failures == 0 ? 0 : 1 |
| 306 | return | 호출자에게 값 또는 제어를 반환합니다: return Failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Main"]
 N0["L68 if"]
 M -->|포함| N0
 N1["L148 foreach"]
 M -->|포함| N1
 N2["L154 switch-expression"]
 N1 -->|포함| N2
 N3["L160 foreach"]
 M -->|포함| N3
 N4["L171 foreach"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Run` · L35–36

[tests/ManualInspection/BackendReadHarness/Program.cs:35–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L35-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Run(System.DateTimeOffset, double, string, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| created | System.DateTimeOffset | None | False /  |
| shift | double | None | True / 0 |
| recipe | string | None | True / "QA" |
| product | string | None | True / "HOST-1" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 36 | method.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 36 | at.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: method.Invoke(null, ["QA", product, "SAME-GLASS", recipe, created, at.AddMinutes(-1), shift, 0d]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: at.AddMinutes(-1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Resolve` · L45–46

[tests/ManualInspection/BackendReadHarness/Program.cs:45–46](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L45-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? Completion, bool Ambiguous) Resolve(string?, System.DateTimeOffset?, Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | (Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? Completion, bool Ambiguous) |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| product | string? | None | False /  |
| created | System.DateTimeOffset? | None | False /  |
| value | Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 46 | method.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: method.Invoke(null,["QA",product,created,value]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Engine` · L308–309

[tests/ManualInspection/BackendReadHarness/Program.cs:308–309](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L308-L309)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Program.Engine(Drilling.UI.Menu.Menus.CManualInspectionSource) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 309 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 309 | engine.Load | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: engine.Load(source.Context,source.Points,source.Values,source.Limits,source.FieldEvaluator,source.StoredInitializedOffsetKeys) |
| 309 | local-declaration | 지역 변수를 선언합니다: var engine=new CManualInspectionWorkspace(); |
| 309 | return | 호출자에게 값 또는 제어를 반환합니다: return engine; |
| 309 | variable-initializer | 변수의 초기값을 지정합니다: engine=new CManualInspectionWorkspace() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExplicitFile` · L310–323

[tests/ManualInspection/BackendReadHarness/Program.cs:310–323](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L310-L323)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<(Program.Fixture Fixture, string Path)> Program.ExplicitFile(string, bool) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<(Program.Fixture Fixture, string Path)> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:516:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| kind | string | None | False /  |
| simulation | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 312 | new Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 312 | f.Review.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 312 | plan.Points.First | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.First<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 313 | new CReviewResultFile | resolved | Drilling.File.ReviewResult.CReviewResultFile.CReviewResultFile(string) · Drilling.File/ReviewResult/CReviewResultFile.cs:9 |
| 313 | file.Save | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.File.ReviewResult.CReviewResultFile.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:121 |
| 313 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_DATA.ST_REVIEW_RESULT_DATA(Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, System.DateTimeOffset, string, string) · Drilling.Common/Review/CReviewManager.cs:4227 |
| 314 | file.Load | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.File.ReviewResult.CReviewResultFile.Load(string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:61 |
| 317 | loaded.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Single<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>() |
| 317 | file.SaveEditedRevision | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.File.ReviewResult.CReviewResultFile.SaveEditedRevision(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE>, System.DateTimeOffset, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:171 |
| 317 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_EDIT_UPDATE.ST_REVIEW_RESULT_EDIT_UPDATE(int, string, string, int, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4289 |
| 317 | DateTimeOffset.Now.AddSeconds | resolved | System.DateTimeOffset System.DateTimeOffset.AddSeconds(double) |
| 319 | System.IO.File.ReadAllTextAsync | resolved | System.Threading.Tasks.Task<string> System.IO.File.ReadAllTextAsync(string, System.Threading.CancellationToken) |
| 319 | True | candidate | OverloadResolutionFailure |
| 319 | text.Contains | resolved | bool string.Contains(string, System.StringComparison) |
| 319 | System.IO.File.WriteAllTextAsync | resolved | System.Threading.Tasks.Task System.IO.File.WriteAllTextAsync(string, string?, System.Threading.CancellationToken) |
| 319 | text.Replace | resolved | string string.Replace(string, string?, System.StringComparison) |
| 320 | file.Load | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Drilling.File.ReviewResult.CReviewResultFile.Load(string, System.Threading.CancellationToken) · Drilling.File/ReviewResult/CReviewResultFile.cs:61 |
| 320 | True | candidate | OverloadResolutionFailure |
| 320 | loaded.Rows.Single | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Single<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Fixture() |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Review.CreateAllPlan(f.Recipe,11) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Points.First(p=>p.Use) |
| 312 | local-declaration | 지역 변수를 선언합니다: var f=new Fixture(); |
| 312 | local-declaration | 지역 변수를 선언합니다: var plan=f.Review.CreateAllPlan(f.Recipe,11); |
| 312 | local-declaration | 지역 변수를 선언합니다: var point=plan.Points.First(p=>p.Use); |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: f=new Fixture() |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: plan=f.Review.CreateAllPlan(f.Recipe,11) |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: point=plan.Points.First(p=>p.Use) |
| 313 | assignment | 값을 대상에 대입합니다: State=EN_REVIEW_POINT_STATE.Ok |
| 313 | assignment | 값을 대상에 대입합니다: Judge="OK" |
| 313 | assignment | 값을 대상에 대입합니다: ErrorX=.002 |
| 313 | assignment | 값을 대상에 대입합니다: ErrorY=-.003 |
| 313 | assignment | 값을 대상에 대입합니다: IsStageSimulation=simulation |
| 313 | assignment | 값을 대상에 대입합니다: IsVisionSimulation=simulation |
| 313 | await | 비동기 완료를 기다립니다: await file.Save(new(plan,[point with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003}],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=simulation,IsVisionSimulation=simulation}) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewResultFile(f.Root+"/Config") |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Save(new(plan,[point with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003}],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=simulation,IsVisionSimulation=simulation}) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(plan,[point with{State=EN_REVIEW_POINT_STATE.Ok,Judge="OK",ErrorX=.002,ErrorY=-.003}],DateTimeOffset.Now,"PAST-GLASS"){IsStageSimulation=simulation,IsVisionSimulation=simulation} |
| 313 | local-declaration | 지역 변수를 선언합니다: var file=new CReviewResultFile(f.Root+"/Config"); |
| 313 | variable-initializer | 변수의 초기값을 지정합니다: file=new CReviewResultFile(f.Root+"/Config") |
| 314 | await | 비동기 완료를 기다립니다: await file.Load(path) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Load(path) |
| 314 | local-declaration | 지역 변수를 선언합니다: var path=file.LastSavedPath!; |
| 314 | local-declaration | 지역 변수를 선언합니다: var loaded=await file.Load(path); |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: path=file.LastSavedPath! |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: loaded=await file.Load(path) |
| 315 | if | 조건에 따라 분기합니다: if (kind is "EDITED" or "MANUAL") |
| 317 | assignment | 값을 대상에 대입합니다: path=await file.SaveEditedRevision(loaded,[new(row.CellNo,row.ShotKey,row.ShotName,row.BeamNo,.002,-.003,"OK")],DateTimeOffset.Now.AddSeconds(1)) |
| 317 | await | 비동기 완료를 기다립니다: await file.SaveEditedRevision(loaded,[new(row.CellNo,row.ShotKey,row.ShotName,row.BeamNo,.002,-.003,"OK")],DateTimeOffset.Now.AddSeconds(1)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Rows.Single() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.SaveEditedRevision(loaded,[new(row.CellNo,row.ShotKey,row.ShotName,row.BeamNo,.002,-.003,"OK")],DateTimeOffset.Now.AddSeconds(1)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(row.CellNo,row.ShotKey,row.ShotName,row.BeamNo,.002,-.003,"OK") |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Now.AddSeconds(1) |
| 317 | local-declaration | 지역 변수를 선언합니다: var row=loaded.Rows.Single(); |
| 317 | variable-initializer | 변수의 초기값을 지정합니다: row=loaded.Rows.Single() |
| 318 | if | 조건에 따라 분기합니다: if (kind=="MANUAL") |
| 319 | await | 비동기 완료를 기다립니다: await System.IO.File.ReadAllTextAsync(path) |
| 319 | await | 비동기 완료를 기다립니다: await System.IO.File.WriteAllTextAsync(path,text.Replace("EDITED","MANUAL",StringComparison.Ordinal)) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllTextAsync(path) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(text.Contains("EDITED",StringComparison.Ordinal)) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Contains("EDITED",StringComparison.Ordinal) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllTextAsync(path,text.Replace("EDITED","MANUAL",StringComparison.Ordinal)) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Replace("EDITED","MANUAL",StringComparison.Ordinal) |
| 319 | local-declaration | 지역 변수를 선언합니다: var text=await System.IO.File.ReadAllTextAsync(path); |
| 319 | variable-initializer | 변수의 초기값을 지정합니다: text=await System.IO.File.ReadAllTextAsync(path) |
| 320 | assignment | 값을 대상에 대입합니다: loaded=await file.Load(path) |
| 320 | await | 비동기 완료를 기다립니다: await file.Load(path) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: file.Load(path) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(loaded.Rows.Single().ResultSource==kind) |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loaded.Rows.Single() |
| 322 | assignment | 값을 대상에 대입합니다: f.Results.Files[path]=loaded |
| 322 | return | 호출자에게 값 또는 제어를 반환합니다: return(f,path); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExplicitFile"]
 N0["L315 if"]
 M -->|포함| N0
 N1["L318 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Root` · L326–326

[tests/ManualInspection/BackendReadHarness/Program.cs:326–326](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L326-L326)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.Fixture.Root |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 326 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 326 | Path.GetTempPath | resolved | string System.IO.Path.GetTempPath() |
| 326 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 326 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetTempPath(), "A3BackendRead", Guid.NewGuid().ToString("N")) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetTempPath() |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 326 | variable-initializer | 변수의 초기값을 지정합니다: Root = Path.Combine(Path.GetTempPath(), "A3BackendRead", Guid.NewGuid().ToString("N")) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Selected` · L327–327

[tests/ManualInspection/BackendReadHarness/Program.cs:327–327](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L327-L327)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.Fixture.Selected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 327 | variable-initializer | 변수의 초기값을 지정합니다: Selected = "QA" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SettingRows` · L328–328

[tests/ManualInspection/BackendReadHarness/Program.cs:328–328](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L328-L328)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_SYSTEM_PARAMETER[] Program.Fixture.SettingRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Managers.ST_SYSTEM_PARAMETER[] |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Recipe` · L329–329

[tests/ManualInspection/BackendReadHarness/Program.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L329-L329)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.ST_RECIPE_DEFINITION Program.Fixture.Recipe |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Drilling.Common.Managers.ST_RECIPE_DEFINITION |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Settings` · L330–330

[tests/ManualInspection/BackendReadHarness/Program.cs:330–330](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L330-L330)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.CSettingManager Program.Fixture.Settings |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Drilling.Common.Managers.CSettingManager |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Review` · L331–331

[tests/ManualInspection/BackendReadHarness/Program.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L331-L331)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.CReviewManager Program.Fixture.Review |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Drilling.Common.Review.CReviewManager |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Results` · L332–332

[tests/ManualInspection/BackendReadHarness/Program.cs:332–332](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L332-L332)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.Results Program.Fixture.Results |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Program.Results |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Offsets` · L333–333

[tests/ManualInspection/BackendReadHarness/Program.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L333-L333)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.File.ReviewOffset.CReviewOffsetFile Program.Fixture.Offsets |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Drilling.File.ReviewOffset.CReviewOffsetFile |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Backend` · L334–334

[tests/ManualInspection/BackendReadHarness/Program.cs:334–334](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L334-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionBackend Program.Fixture.Backend |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionBackend |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L335–350

[tests/ManualInspection/BackendReadHarness/Program.cs:335–350](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L335-L350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Program.Fixture.Fixture(System.Collections.Generic.Dictionary<string, string>?, System.Collections.Generic.Dictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:27790:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeOverrides | System.Collections.Generic.Dictionary<string, string>? | None | True / null |
| settingOverrides | System.Collections.Generic.Dictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 337 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 338 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 340 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 340 | values.Select(p => new ST_RECIPE_PARAMETER(p.Key,p.Value,"","",p.Value,Key:p.Key)).ToArray | resolved | Drilling.Common.Managers.ST_RECIPE_PARAMETER[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToArray<Drilling.Common.Managers.ST_RECIPE_PARAMETER>() |
| 340 | values.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Select<System.Collections.Generic.KeyValuePair<string, string>, Drilling.Common.Managers.ST_RECIPE_PARAMETER>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, Drilling.Common.Managers.ST_RECIPE_PARAMETER>) |
| 340 | new ST_RECIPE_PARAMETER | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 341 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 344 | settings.Select(p => new ST_SYSTEM_PARAMETER(EN_SETTING_TAB.Option,p.Key,p.Value,"","",Key:p.Key)).ToArray | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER[] System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.ToArray<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>() |
| 344 | settings.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Select<System.Collections.Generic.KeyValuePair<string, string>, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 344 | new ST_SYSTEM_PARAMETER | candidate | OverloadResolutionFailure |
| 345 | new | resolved | Drilling.Common.Managers.CSettingManager.CSettingManager(Drilling.Common.Managers.CSettingFileBase, Drilling.Common.Managers.CInterfaceFileBase, Drilling.Common.Interface.CInterfaceManager) · Drilling.Common/Managers/CSettingManager.cs:14 |
| 345 | new SettingsFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 346 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 347 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 348 | new | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 349 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 349 | new | resolved | Drilling.Common.Managers.CRecipeManager.CRecipeManager(Drilling.Common.Managers.CRecipeFileBase) · Drilling.Common/Managers/CRecipeManager.cs:11 |
| 349 | new RecipesFile | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Root) |
| 338 | assignment | 값을 대상에 대입합니다: ["MAX_CELL_NUMBER"]="1" |
| 338 | assignment | 값을 대상에 대입합니다: ["GLASS_SIZE_X"]="100" |
| 338 | assignment | 값을 대상에 대입합니다: ["GLASS_SIZE_Y"]="200" |
| 338 | assignment | 값을 대상에 대입합니다: ["PIXEL_SIZE"]="0.1" |
| 338 | assignment | 값을 대상에 대입합니다: ["SPLITED_BEAM_COUNT"]="4" |
| 338 | assignment | 값을 대상에 대입합니다: ["MODEL1_NUM_OF_PIXEL_X"]="8" |
| 338 | assignment | 값을 대상에 대입합니다: ["MODEL1_NUM_OF_PIXEL_Y"]="8" |
| 338 | assignment | 값을 대상에 대입합니다: ["MODEL1_PITCH"]="1" |
| 338 | assignment | 값을 대상에 대입합니다: ["CELL1_ALIGN_TO_1ST_PIXEL_X"]="1" |
| 338 | assignment | 값을 대상에 대입합니다: ["CELL1_ALIGN_TO_1ST_PIXEL_Y"]="1" |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string> { ["MAX_CELL_NUMBER"]="1", ["GLASS_SIZE_X"]="100", ["GLASS_SIZE_Y"]="200", ["PIXEL_SIZE"]="0.1", ["SPLITED_BEAM_COUNT"]="4", ["MODEL1_NUM_OF_PIXEL_X"]="8", ["MODEL1_NUM_OF_PIXEL_Y"]="8", ["… |
| 338 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<string, string> { ["MAX_CELL_NUMBER"]="1", ["GLASS_SIZE_X"]="100", ["GLASS_SIZE_Y"]="200", ["PIXEL_SIZE"]="0.1", ["SPLITED_BEAM_COUNT"]="4", ["MODEL1_NUM_OF_PIXEL_X"]="8", ["MODEL1_NUM_OF_PIXEL_Y"]="8", |
| 338 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<string, string> { ["MAX_CELL_NUMBER"]="1", ["GLASS_SIZE_X"]="100", ["GLASS_SIZE_Y"]="200", ["PIXEL_SIZE"]="0.1", ["SPLITED_BEAM_COUNT"]="4", ["MODEL1_NUM_OF_PIXEL_X"]="8", ["MODEL1_NUM_OF_PIXEL_Y"]="8", ["M |
| 339 | assignment | 값을 대상에 대입합니다: values[p.Key]=p.Value |
| 339 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in recipeOverrides) |
| 339 | if | 조건에 따라 분기합니다: if (recipeOverrides is not null) |
| 340 | assignment | 값을 대상에 대입합니다: Recipe = new("QA", "QA", values.Select(p => new ST_RECIPE_PARAMETER(p.Key,p.Value,"","",p.Value,Key:p.Key)).ToArray(), []) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA", "QA", values.Select(p => new ST_RECIPE_PARAMETER(p.Key,p.Value,"","",p.Value,Key:p.Key)).ToArray(), []) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Select(p => new ST_RECIPE_PARAMETER(p.Key,p.Value,"","",p.Value,Key:p.Key)).ToArray() |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Select(p => new ST_RECIPE_PARAMETER(p.Key,p.Value,"","",p.Value,Key:p.Key)) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_RECIPE_PARAMETER(p.Key,p.Value,"","",p.Value,Key:p.Key) |
| 341 | assignment | 값을 대상에 대입합니다: ["AK_MARGIN_X"]="0" |
| 341 | assignment | 값을 대상에 대입합니다: ["AK_MARGIN_Y"]="0" |
| 341 | assignment | 값을 대상에 대입합니다: ["H01_AK_POSITION_X"]="0" |
| 341 | assignment | 값을 대상에 대입합니다: ["HeadGapX"]="110" |
| 341 | assignment | 값을 대상에 대입합니다: ["STAGE_SCAN_DIRECTION_Y"]="-1" |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string> { ["AK_MARGIN_X"]="0",["AK_MARGIN_Y"]="0",["H01_AK_POSITION_X"]="0",["HeadGapX"]="110",["STAGE_SCAN_DIRECTION_Y"]="-1" } |
| 341 | local-declaration | 지역 변수를 선언합니다: var settings = new Dictionary<string, string> { ["AK_MARGIN_X"]="0",["AK_MARGIN_Y"]="0",["H01_AK_POSITION_X"]="0",["HeadGapX"]="110",["STAGE_SCAN_DIRECTION_Y"]="-1" }; |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: settings = new Dictionary<string, string> { ["AK_MARGIN_X"]="0",["AK_MARGIN_Y"]="0",["H01_AK_POSITION_X"]="0",["HeadGapX"]="110",["STAGE_SCAN_DIRECTION_Y"]="-1" } |
| 342 | assignment | 값을 대상에 대입합니다: settings[$"H{i:00}_USE"]= i==1 ? "ON" : "OFF" |
| 342 | assignment | 값을 대상에 대입합니다: settings[$"H{i:00}_SCAN_FIELD_WIDTH_X"]="110" |
| 342 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==1 ? "ON" : "OFF" |
| 342 | for | 초기화·조건·증감이 있는 반복입니다: for (var i=1; i<=8; i++) |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: i=1 |
| 343 | assignment | 값을 대상에 대입합니다: settings[p.Key]=p.Value |
| 343 | foreach | 컬렉션 요소를 순회합니다: foreach (var p in settingOverrides) |
| 343 | if | 조건에 따라 분기합니다: if (settingOverrides is not null) |
| 344 | assignment | 값을 대상에 대입합니다: SettingRows = settings.Select(p => new ST_SYSTEM_PARAMETER(EN_SETTING_TAB.Option,p.Key,p.Value,"","",Key:p.Key)).ToArray() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.Select(p => new ST_SYSTEM_PARAMETER(EN_SETTING_TAB.Option,p.Key,p.Value,"","",Key:p.Key)).ToArray() |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.Select(p => new ST_SYSTEM_PARAMETER(EN_SETTING_TAB.Option,p.Key,p.Value,"","",Key:p.Key)) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_SYSTEM_PARAMETER(EN_SETTING_TAB.Option,p.Key,p.Value,"","",Key:p.Key) |
| 345 | assignment | 값을 대상에 대입합니다: Settings = new(new SettingsFile(this), null!, null!) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new SettingsFile(this), null!, null!) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SettingsFile(this) |
| 346 | assignment | 값을 대상에 대입합니다: Results = new(Root + "/Data/Review") |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Root + "/Data/Review") |
| 347 | assignment | 값을 대상에 대입합니다: Review = new(Results, null!, Settings) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Results, null!, Settings) |
| 348 | assignment | 값을 대상에 대입합니다: Offsets = new(Root + "/Config") |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Root + "/Config") |
| 349 | assignment | 값을 대상에 대입합니다: Backend = new(Review, new(new RecipesFile(this)), Settings, Results, Offsets, () => Selected, null, () => { }) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Review, new(new RecipesFile(this)), Settings, Results, Offsets, () => Selected, null, () => { }) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(new RecipesFile(this)) |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RecipesFile(this) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L339 foreach"]
 M -->|포함| N0
 N1["L339 if"]
 M -->|포함| N1
 N2["L342 for"]
 M -->|포함| N2
 N3["L343 foreach"]
 M -->|포함| N3
 N4["L343 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RootPath` · L354–354

[tests/ManualInspection/BackendReadHarness/Program.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L354-L354)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.Results.RootPath |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30020:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `OnList` · L355–355

[tests/ManualInspection/BackendReadHarness/Program.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L355-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Threading.Tasks.Task>? Program.Results.OnList |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<System.Threading.Tasks.Task>? |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30020:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Catalog` · L356–356

[tests/ManualInspection/BackendReadHarness/Program.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L356-L356)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> Program.Results.Catalog |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30020:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 356 | variable-initializer | 변수의 초기값을 지정합니다: Catalog = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Files` · L357–357

[tests/ManualInspection/BackendReadHarness/Program.cs:357–357](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L357-L357)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Program.Results.Files |
| 접근/수식자 | Public / public, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30020:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 357 | variable-initializer | 변수의 초기값을 지정합니다: Files = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ListCorrectionResults` · L358–358

[tests/ManualInspection/BackendReadHarness/Program.cs:358–358](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L358-L358)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> Program.Results.ListCorrectionResults(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override, async |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_CATALOG_ITEM>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30020:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 358 | OnList | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 358 | await | 비동기 완료를 기다립니다: await OnList() |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnList() |
| 358 | if | 조건에 따라 분기합니다: if (OnList is not null) |
| 358 | return | 호출자에게 값 또는 제어를 반환합니다: return Catalog; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ListCorrectionResults"]
 N0["L358 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Load` · L359–359

[tests/ManualInspection/BackendReadHarness/Program.cs:359–359](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L359-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> Program.Results.Load(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30020:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 359 | Task.FromResult | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA> System.Threading.Tasks.Task.FromResult<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(Files[path]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L360–360

[tests/ManualInspection/BackendReadHarness/Program.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L360-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Results.Save(Drilling.Common.Review.ST_REVIEW_RESULT_DATA, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30020:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| result | Drilling.Common.Review.ST_REVIEW_RESULT_DATA | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 360 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 360 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Load` · L364–364

[tests/ManualInspection/BackendReadHarness/Program.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L364-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> Program.SettingsFile.Load(Drilling.Common.Managers.EN_SETTING_TAB, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30866:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| section | Drilling.Common.Managers.EN_SETTING_TAB | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | conditional-expression | 조건에 따라 결과식을 선택합니다: section == EN_SETTING_TAB.Option ? f.SettingRows : [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L365–365

[tests/ManualInspection/BackendReadHarness/Program.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L365-L365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.SettingsFile.Save(Drilling.Common.Managers.EN_SETTING_TAB, System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30866:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| section | Drilling.Common.Managers.EN_SETTING_TAB | None | False /  |
| parameters | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 365 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 365 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadHistory` · L366–366

[tests/ManualInspection/BackendReadHarness/Program.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L366-L366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SETTING_HISTORY> Program.SettingsFile.LoadHistory(Drilling.Common.Managers.EN_SETTING_TAB, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SETTING_HISTORY> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:30866:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| section | Drilling.Common.Managers.EN_SETTING_TAB | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAll` · L370–370

[tests/ManualInspection/BackendReadHarness/Program.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L370-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Program.RecipesFile.LoadAll(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:31483:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 370 | Task.FromResult<IReadOnlyList<ST_RECIPE_DEFINITION>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<IReadOnlyList<ST_RECIPE_DEFINITION>>([f.Recipe]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Find` · L371–371

[tests/ManualInspection/BackendReadHarness/Program.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L371-L371)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> Program.RecipesFile.Find(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:31483:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 371 | Task.FromResult<ST_RECIPE_DEFINITION?> | resolved | System.Threading.Tasks.Task<Drilling.Common.Managers.ST_RECIPE_DEFINITION?> System.Threading.Tasks.Task.FromResult<Drilling.Common.Managers.ST_RECIPE_DEFINITION?>(Drilling.Common.Managers.ST_RECIPE_DEFINITION?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<ST_RECIPE_DEFINITION?>(f.Recipe) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L372–372

[tests/ManualInspection/BackendReadHarness/Program.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L372-L372)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipesFile.Save(Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:31483:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 372 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 372 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Rename` · L373–373

[tests/ManualInspection/BackendReadHarness/Program.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L373-L373)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipesFile.Rename(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:31483:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| oldRecipeId | string | None | False /  |
| newRecipeId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 373 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 373 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Delete` · L374–374

[tests/ManualInspection/BackendReadHarness/Program.cs:374–374](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L374-L374)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipesFile.Delete(string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:31483:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 374 | new NotSupportedException | resolved | System.NotSupportedException.NotSupportedException() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new NotSupportedException() |
| 374 | throw | 예외를 발생/전달합니다: throw new NotSupportedException() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadHistory` · L375–375

[tests/ManualInspection/BackendReadHarness/Program.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L375-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> Program.RecipesFile.LoadHistory(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:31483:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 375 | Task.FromResult<IReadOnlyList<ST_RECIPE_HISTORY>> | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>> System.Threading.Tasks.Task.FromResult<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>>(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_HISTORY>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult<IReadOnlyList<ST_RECIPE_HISTORY>>([]) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecordSelection` · L376–376

[tests/ManualInspection/BackendReadHarness/Program.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/BackendReadHarness/Program.cs#L376-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RecipesFile.RecordSelection(string, string, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, override |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/Program.cs:31483:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| previousRecipeId | string | None | False /  |
| recipeId | string | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
