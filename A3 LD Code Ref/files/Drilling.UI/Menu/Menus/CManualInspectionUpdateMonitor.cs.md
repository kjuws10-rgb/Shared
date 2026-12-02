# Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 2f237b8efa8ee47de8aa6af04f4d934474bea4e3bcb759217dfbad1591bb9b8b |
| 파일 분류 | code |
| 원본 크기/행 | 3,670 bytes / 69 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/e6babf298508d6649572.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionUpdateMonitor | ClassDeclaration | 10–69 | CManualInspectionUpdateMonitor: IDisposable |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _watchers | FieldDeclaration | L12–12 | System.Collections.Generic.List<System.IO.FileSystemWatcher> Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._watchers |
| _roots | FieldDeclaration | L13–13 | string[] Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._roots |
| _changed | FieldDeclaration | L14–14 | System.Action Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._changed |
| _debounce | FieldDeclaration | L15–15 | System.Threading.Timer Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._debounce |
| _disposed | FieldDeclaration | L16–16 | int Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._disposed |
| .ctor | ConstructorDeclaration | L18–38 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.CManualInspectionUpdateMonitor(System.Collections.Generic.IEnumerable<string>, System.Action, System.TimeSpan?) |
| _delay | FieldDeclaration | L40–40 | System.TimeSpan Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._delay |
| ExistingAncestor | MethodDeclaration | L41–46 | string? Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.ExistingAncestor(string) |
| FileChanged | MethodDeclaration | L47–47 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.FileChanged(object, System.IO.FileSystemEventArgs) |
| Schedule | MethodDeclaration | L48–56 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Schedule(string?, bool) |
| Notify | MethodDeclaration | L57–62 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Notify() |
| Dispose | MethodDeclaration | L63–68 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Dispose() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_watchers` · L12–12

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<System.IO.FileSystemWatcher> Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._watchers |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<System.IO.FileSystemWatcher> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: _watchers = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_roots` · L13–13

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._roots |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_changed` · L14–14

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._changed |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Action |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_debounce` · L15–15

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Timer Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._debounce |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.Timer |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_disposed` · L16–16

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._disposed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L18–38

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:18–38](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L18-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.CManualInspectionUpdateMonitor(System.Collections.Generic.IEnumerable<string>, System.Action, System.TimeSpan?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| roots | System.Collections.Generic.IEnumerable<string> | None | False /  |
| changed | System.Action | None | False /  |
| debounce | System.TimeSpan? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L263-L263) | new CManualInspectionUpdateMonitor | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L278-L278) | new CManualInspectionUpdateMonitor | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:291–291](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L291-L291) | new CManualInspectionUpdateMonitor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) .Select(p => p.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar)) .Distinct(StringComparer.OrdinalIgnoreCase).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 20 | roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) .Select(p => p.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar)) .Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 20 | roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 20 | roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 20 | roots.Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 20 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 21 | p.TrimEnd | resolved | string string.TrimEnd(params System.ReadOnlySpan<char>) |
| 24 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 25 | new Timer | resolved | System.Threading.Timer.Timer(System.Threading.TimerCallback, object?, System.TimeSpan, System.TimeSpan) |
| 25 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Notify() · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:57 |
| 26 | _roots.Select(root => ExistingAncestor(Path.GetDirectoryName(root) ?? root)).Where(p => p is not null).Distinct | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<string?>.Distinct<string?>(System.Collections.Generic.IEqualityComparer<string?>?) |
| 26 | _roots.Select(root => ExistingAncestor(Path.GetDirectoryName(root) ?? root)).Where | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<string?>.Where<string?>(System.Func<string?, bool>) |
| 26 | _roots.Select | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<string>.Select<string, string?>(System.Func<string, string?>) |
| 26 | ExistingAncestor | resolved | string? Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.ExistingAncestor(string) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:41 |
| 26 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 28 | new FileSystemWatcher | resolved | System.IO.FileSystemWatcher.FileSystemWatcher(string, string) |
| 34 | Schedule | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Schedule(string?, bool) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:48 |
| 34 | Schedule | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Schedule(string?, bool) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:48 |
| 35 | Schedule | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Schedule(string?, bool) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:48 |
| 36 | _watchers.Add | resolved | void System.Collections.Generic.List<System.IO.FileSystemWatcher>.Add(System.IO.FileSystemWatcher) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: roots.Where(p => !string.IsNullOrWhiteSpace(p)) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(p) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) .Select(p => p.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar)) |
| 20 | assignment | 값을 대상에 대입합니다: _roots = roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) .Select(p => p.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar)) .Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) .Select(p => p.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar)) .Distinct(StringComparer.OrdinalIgnoreCase).ToArray() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: roots.Where(p => !string.IsNullOrWhiteSpace(p)).Select(Path.GetFullPath) .Select(p => p.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar)) .Distinct(StringComparer.OrdinalIgnoreCase) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.TrimEnd(Path.DirectorySeparatorChar, Path.AltDirectorySeparatorChar) |
| 23 | assignment | 값을 대상에 대입합니다: _changed = changed |
| 24 | assignment | 값을 대상에 대입합니다: _delay = debounce ?? TimeSpan.FromMilliseconds(650) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(650) |
| 25 | assignment | 값을 대상에 대입합니다: _debounce = new Timer(_ => Notify(), null, Timeout.InfiniteTimeSpan, Timeout.InfiniteTimeSpan) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Timer(_ => Notify(), null, Timeout.InfiniteTimeSpan, Timeout.InfiniteTimeSpan) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roots.Select(root => ExistingAncestor(Path.GetDirectoryName(root) ?? root)).Where(p => p is not null).Distinct(StringComparer.OrdinalIgnoreCase) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roots.Select(root => ExistingAncestor(Path.GetDirectoryName(root) ?? root)).Where(p => p is not null) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roots.Select(root => ExistingAncestor(Path.GetDirectoryName(root) ?? root)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExistingAncestor(Path.GetDirectoryName(root) ?? root) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(root) |
| 26 | foreach | 컬렉션 요소를 순회합니다: foreach (var ancestor in _roots.Select(root => ExistingAncestor(Path.GetDirectoryName(root) ?? root)).Where(p => p is not null).Distinct(StringComparer.OrdinalIgnoreCase)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FileSystemWatcher(ancestor!, "*") { IncludeSubdirectories = true, NotifyFilter = NotifyFilters.FileName &#124; NotifyFilters.LastWrite &#124; NotifyFilters.Size &#124; NotifyFilters.DirectoryName } |
| 28 | local-declaration | 지역 변수를 선언합니다: var watcher = new FileSystemWatcher(ancestor!, "*") { IncludeSubdirectories = true, NotifyFilter = NotifyFilters.FileName &#124; NotifyFilters.LastWrite &#124; NotifyFilters.Size &#124; NotifyFilters.DirectoryName }; |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: watcher = new FileSystemWatcher(ancestor!, "*") { IncludeSubdirectories = true, NotifyFilter = NotifyFilters.FileName &#124; NotifyFilters.LastWrite &#124; NotifyFilters.Size &#124; NotifyFilters.DirectoryName } |
| 30 | assignment | 값을 대상에 대입합니다: IncludeSubdirectories = true |
| 31 | assignment | 값을 대상에 대입합니다: NotifyFilter = NotifyFilters.FileName &#124; NotifyFilters.LastWrite &#124; NotifyFilters.Size &#124; NotifyFilters.DirectoryName |
| 33 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: watcher.Created += FileChanged |
| 33 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: watcher.Changed += FileChanged |
| 33 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: watcher.Deleted += FileChanged |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Schedule(e.FullPath, true) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Schedule(e.OldFullPath, true) |
| 34 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: watcher.Renamed += (_, e) => { Schedule(e.FullPath, true); Schedule(e.OldFullPath, true); } |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Schedule(null) |
| 35 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: watcher.Error += (_, _) => Schedule(null) |
| 36 | assignment | 값을 대상에 대입합니다: watcher.EnableRaisingEvents = true |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _watchers.Add(watcher) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L26 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_delay` · L40–40

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.TimeSpan Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor._delay |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.TimeSpan |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExistingAncestor` · L41–46

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:41–46](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L41-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.ExistingAncestor(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| root | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L26-L26) | ExistingAncestor | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 43 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 44 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 43 | assignment | 값을 대상에 대입합니다: path = Path.GetDirectoryName(path) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(path) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: path = root |
| 43 | for | 초기화·조건·증감이 있는 반복입니다: for (var path = root; !string.IsNullOrEmpty(path); path = Path.GetDirectoryName(path)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(path) |
| 44 | if | 조건에 따라 분기합니다: if (Directory.Exists(path)) |
| 44 | return | 호출자에게 값 또는 제어를 반환합니다: return path; |
| 45 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExistingAncestor"]
 N0["L43 for"]
 M -->|포함| N0
 N1["L44 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FileChanged` · L47–47

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.FileChanged(object, System.IO.FileSystemEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | System.IO.FileSystemEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 47 | Schedule | resolved | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Schedule(string?, bool) · Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:48 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Schedule(e.FullPath, e.ChangeType == WatcherChangeTypes.Deleted) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Schedule` · L48–56

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:48–56](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L48-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Schedule(string?, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string? | None | False /  |
| structural | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L34-L34) | Schedule | False |
| [Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L34-L34) | Schedule | False |
| [Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L35-L35) | Schedule | False |
| [Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L47-L47) | Schedule | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 50 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 51 | _roots.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 51 | path.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 52 | path.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 53 | root.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 54 | path.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |
| 54 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 54 | System.IO.File.Exists | resolved | bool System.IO.File.Exists(string?) |
| 55 | _debounce.Change | resolved | bool System.Threading.Timer.Change(System.TimeSpan, System.TimeSpan) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _disposed) |
| 50 | if | 조건에 따라 분기합니다: if (Volatile.Read(ref _disposed) != 0) |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.Equals(root, StringComparison.OrdinalIgnoreCase) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _roots.Any(root => path.Equals(root, StringComparison.OrdinalIgnoreCase) &#124;&#124; path.StartsWith(root + Path.DirectorySeparatorChar, StringComparison.OrdinalIgnoreCase) &#124;&#124; root.StartsWith(path + Path.DirectorySeparatorChar, S… |
| 51 | if | 조건에 따라 분기합니다: if (path is not null && (!_roots.Any(root => path.Equals(root, StringComparison.OrdinalIgnoreCase) &#124;&#124; path.StartsWith(root + Path.DirectorySeparatorChar, StringComparison.OrdinalIgnoreCase) &#124;&#124; root.StartsWith(path + Path.Dir…) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.StartsWith(root + Path.DirectorySeparatorChar, StringComparison.OrdinalIgnoreCase) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: root.StartsWith(path + Path.DirectorySeparatorChar, StringComparison.OrdinalIgnoreCase) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: path.EndsWith(".csv", StringComparison.OrdinalIgnoreCase) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(path) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.Exists(path) |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _debounce.Change(_delay, Timeout.InfiniteTimeSpan) |
| 55 | catch | 지정 예외를 처리합니다: catch (ObjectDisposedException) |
| 55 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Schedule"]
 N0["L50 if"]
 M -->|포함| N0
 N1["L51 if"]
 M -->|포함| N1
 N2["L55 catch"]
 M -->|포함| N2
 N3["L55 try"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Notify` · L57–62

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:57–62](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L57-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Notify() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L25-L25) | Notify | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 59 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |
| 60 | _changed | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 61 | System.Diagnostics.Trace.TraceError | resolved | void System.Diagnostics.Trace.TraceError(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _disposed) |
| 59 | if | 조건에 따라 분기합니다: if (Volatile.Read(ref _disposed) != 0) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _changed() |
| 60 | try | 예외 처리 범위입니다: try |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Trace.TraceError("Manual Inspection update notification: " + e.Message) |
| 61 | catch | 지정 예외를 처리합니다: catch (Exception e) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Notify"]
 N0["L59 if"]
 M -->|포함| N0
 N1["L60 try"]
 M -->|포함| N1
 N2["L61 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Dispose` · L63–68

[Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:63–68](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs#L63-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionUpdateMonitor.Dispose() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs:397:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L165-L165) | .Dispose | False |
| [tests/ManualInspection/ControllerHarness/SyncCases.cs:281–281](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/ControllerHarness/SyncCases.cs#L281-L281) | monitor.Dispose | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | Interlocked.Exchange | resolved | int System.Threading.Interlocked.Exchange(ref int, int) |
| 66 | watcher.Dispose | resolved | void System.ComponentModel.Component.Dispose() |
| 67 | _debounce.Dispose | resolved | void System.Threading.Timer.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Exchange(ref _disposed, 1) |
| 65 | if | 조건에 따라 분기합니다: if (Interlocked.Exchange(ref _disposed, 1) != 0) |
| 65 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: watcher.Dispose() |
| 66 | foreach | 컬렉션 요소를 순회합니다: foreach (var watcher in _watchers) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _debounce.Dispose() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Dispose"]
 N0["L65 if"]
 M -->|포함| N0
 N1["L66 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CManualInspectionUpdateMonitor.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
