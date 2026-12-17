# Drilling.UI/Popup/CPasswordInputDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | ecc1edb65d34914c2fcb293096bda0ae3c4ac9aa7c6e39e5f213986c8bf9bc88 |
| 파일 분류 | code |
| 원본 크기/행 | 3,362 bytes / 122 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/c85611a91d6d3538e5df.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CPasswordInputDialog | ClassDeclaration | 7–122 | CPasswordInputDialog: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| SelectPasswordText | FieldDeclaration | L9–11 | System.Reflection.MethodInfo? Drilling.UI.Popup.CPasswordInputDialog.SelectPasswordText |
| .ctor | ConstructorDeclaration | L13–20 | Drilling.UI.Popup.CPasswordInputDialog.CPasswordInputDialog(string, string) |
| ResultPassword | PropertyDeclaration | L22–28 | string Drilling.UI.Popup.CPasswordInputDialog.ResultPassword |
| get_ResultPassword | GetAccessorDeclaration | L24–27 | string Drilling.UI.Popup.CPasswordInputDialog.ResultPassword.get |
| BuildKeys | MethodDeclaration | L30–61 | void Drilling.UI.Popup.CPasswordInputDialog.BuildKeys() |
| SelectItem | LocalFunctionStatement | L32–35 | string SelectItem(char) |
| KeyClick | MethodDeclaration | L63–70 | void Drilling.UI.Popup.CPasswordInputDialog.KeyClick(object, RoutedEventArgs) |
| SpaceClick | MethodDeclaration | L72–76 | void Drilling.UI.Popup.CPasswordInputDialog.SpaceClick(object, RoutedEventArgs) |
| BackClick | MethodDeclaration | L78–85 | void Drilling.UI.Popup.CPasswordInputDialog.BackClick(object, RoutedEventArgs) |
| ClearClick | MethodDeclaration | L87–91 | void Drilling.UI.Popup.CPasswordInputDialog.ClearClick(object, RoutedEventArgs) |
| MoveCaretToEnd | MethodDeclaration | L93–97 | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() |
| CancelClick | MethodDeclaration | L99–102 | void Drilling.UI.Popup.CPasswordInputDialog.CancelClick(object, RoutedEventArgs) |
| OkClick | MethodDeclaration | L104–107 | void Drilling.UI.Popup.CPasswordInputDialog.OkClick(object, RoutedEventArgs) |
| WindowKeyDown | MethodDeclaration | L109–121 | void Drilling.UI.Popup.CPasswordInputDialog.WindowKeyDown(object, KeyEventArgs) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `SelectPasswordText` · L9–11

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:9–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L9-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Reflection.MethodInfo? Drilling.UI.Popup.CPasswordInputDialog.SelectPasswordText |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Reflection.MethodInfo? |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | typeof(PasswordBox).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(PasswordBox).GetMethod( "Select", BindingFlags.Instance &#124; BindingFlags.NonPublic) |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: SelectPasswordText = typeof(PasswordBox).GetMethod( "Select", BindingFlags.Instance &#124; BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L13–20

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:13–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L13-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CPasswordInputDialog.CPasswordInputDialog(string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| password | string | None | True / "" |
| heading | string | None | True / "PM Password" |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1460–1463](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L1460-L1463) | new CPasswordInputDialog | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.Tilt.cs#L41-L41) | new CPasswordInputDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | InitializeComponent | unresolved | None |
| 18 | BuildKeys | resolved | void Drilling.UI.Popup.CPasswordInputDialog.BuildKeys() · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:30 |
| 19 | MoveCaretToEnd | resolved | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:93 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 16 | assignment | 값을 대상에 대입합니다: PasswordHeading.Text = heading |
| 17 | assignment | 값을 대상에 대입합니다: PasswordInput.Password = password |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildKeys() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCaretToEnd() |
| 19 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => MoveCaretToEnd() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultPassword` · L22–28

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:22–28](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L22-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CPasswordInputDialog.ResultPassword |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultPassword` · L24–27

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:24–27](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L24-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CPasswordInputDialog.ResultPassword.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return PasswordInput.Password; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildKeys` · L30–61

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:30–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L30-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.BuildKeys() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L18-L18) | BuildKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<char>.Select<char, string>(System.Func<char, string>) |
| 39 | new Button | unresolved | None |
| 43 | FindResource | unresolved | None |
| 46 | KeyGrid.Children.Add | unresolved | None |
| 49 | new Button | unresolved | None |
| 49 | FindResource | unresolved | None |
| 54 | char.IsLetter | resolved | bool char.IsLetter(char) |
| 56 | char.IsUpper | resolved | bool char.IsUpper(char) |
| 56 | text.ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 56 | text.ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 58 | MoveCaretToEnd | resolved | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:93 |
| 60 | KeyGrid.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(SelectItem) |
| 37 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(SelectItem)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") } |
| 39 | local-declaration | 지역 변수를 선언합니다: var button = new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") }; |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: button = new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") } |
| 41 | assignment | 값을 대상에 대입합니다: Content = key |
| 42 | assignment | 값을 대상에 대입합니다: Tag = key |
| 43 | assignment | 값을 대상에 대입합니다: Style = (Style)FindResource("KeyButton") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("KeyButton") |
| 45 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: button.Click += KeyClick |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyGrid.Children.Add(button) |
| 49 | assignment | 값을 대상에 대입합니다: Content = "A/a" |
| 49 | assignment | 값을 대상에 대입합니다: Style = (Style)FindResource("KeyButton") |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Button { Content = "A/a", Style = (Style)FindResource("KeyButton") } |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("KeyButton") |
| 49 | local-declaration | 지역 변수를 선언합니다: var toggleCase = new Button { Content = "A/a", Style = (Style)FindResource("KeyButton") }; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: toggleCase = new Button { Content = "A/a", Style = (Style)FindResource("KeyButton") } |
| 50 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: toggleCase.Click += (_, _) => { foreach (Button key in KeyGrid.Children) { if (key.Tag is not string { Length: 1 } text &#124;&#124; !char.IsLetter(text[0])) continue; key.Content = key.Tag = char.IsUpper(text[0]) ? text.ToLowerInvariant()  |
| 52 | foreach | 컬렉션 요소를 순회합니다: foreach (Button key in KeyGrid.Children) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsLetter(text[0]) |
| 54 | if | 조건에 따라 분기합니다: if (key.Tag is not string { Length: 1 } text &#124;&#124; !char.IsLetter(text[0])) |
| 55 | continue | 다음 반복으로 진행합니다: continue; |
| 56 | assignment | 값을 대상에 대입합니다: key.Content = key.Tag = char.IsUpper(text[0]) ? text.ToLowerInvariant() : text.ToUpperInvariant() |
| 56 | assignment | 값을 대상에 대입합니다: key.Tag = char.IsUpper(text[0]) ? text.ToLowerInvariant() : text.ToUpperInvariant() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsUpper(text[0]) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.ToLowerInvariant() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.ToUpperInvariant() |
| 56 | conditional-expression | 조건에 따라 결과식을 선택합니다: char.IsUpper(text[0]) ? text.ToLowerInvariant() : text.ToUpperInvariant() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCaretToEnd() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyGrid.Children.Add(toggleCase) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildKeys"]
 N0["L37 foreach"]
 M -->|포함| N0
 N1["L52 foreach"]
 M -->|포함| N1
 N2["L54 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectItem` · L32–35

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:32–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L32-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string SelectItem(char) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | char | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | value.ToString | resolved · 동적 구현 선택 가능 | string char.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString() |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToString(); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `KeyClick` · L63–70

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:63–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L63-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.KeyClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 68 | MoveCaretToEnd | resolved | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:93 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | if | 조건에 따라 분기합니다: if (sender is Button { Tag: string key }) |
| 67 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PasswordInput.Password += key |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCaretToEnd() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["KeyClick"]
 N0["L65 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SpaceClick` · L72–76

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:72–76](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L72-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.SpaceClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | MoveCaretToEnd | resolved | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:93 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: PasswordInput.Password += " " |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCaretToEnd() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BackClick` · L78–85

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:78–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L78-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.BackClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 83 | MoveCaretToEnd | resolved | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:93 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | if | 조건에 따라 분기합니다: if (PasswordInput.Password.Length > 0) |
| 82 | assignment | 값을 대상에 대입합니다: PasswordInput.Password = PasswordInput.Password[..^1] |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCaretToEnd() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BackClick"]
 N0["L80 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearClick` · L87–91

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:87–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L87-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.ClearClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 89 | PasswordInput.Clear | unresolved | None |
| 90 | MoveCaretToEnd | resolved | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() · Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:93 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PasswordInput.Clear() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MoveCaretToEnd() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveCaretToEnd` · L93–97

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:93–97](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L93-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.MoveCaretToEnd() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L19-L19) | MoveCaretToEnd | False |
| [Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L58-L58) | MoveCaretToEnd | False |
| [Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L68-L68) | MoveCaretToEnd | False |
| [Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L75-L75) | MoveCaretToEnd | False |
| [Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L83-L83) | MoveCaretToEnd | False |
| [Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L90-L90) | MoveCaretToEnd | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 95 | PasswordInput.Focus | unresolved | None |
| 96 | .Invoke | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PasswordInput.Focus() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(PasswordInput, new object[] { PasswordInput.Password.Length, 0 }) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelClick` · L99–102

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:99–102](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L99-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.CancelClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 101 | assignment | 값을 대상에 대입합니다: DialogResult = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OkClick` · L104–107

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:104–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L104-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.OkClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 106 | assignment | 값을 대상에 대입합니다: DialogResult = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WindowKeyDown` · L109–121

[Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:109–121](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs#L109-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CPasswordInputDialog.WindowKeyDown(object, KeyEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CPasswordInputDialog.xaml.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 111 | if | 조건에 따라 분기합니다: if (e.Key == Key.Enter) |
| 113 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 114 | assignment | 값을 대상에 대입합니다: DialogResult = true |
| 116 | else | 앞 조건이 거짓인 경로입니다: else |
| 116 | if | 조건에 따라 분기합니다: if (e.Key == Key.Escape) |
| 118 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 119 | assignment | 값을 대상에 대입합니다: DialogResult = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WindowKeyDown"]
 N0["L111 if"]
 M -->|포함| N0
 N1["L116 else"]
 N0 -->|포함| N1
 N2["L116 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CPasswordInputDialog.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
