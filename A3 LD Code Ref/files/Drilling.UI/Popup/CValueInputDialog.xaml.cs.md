# Drilling.UI/Popup/CValueInputDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | e1b2795f94c03a68a562aef8512a76b23cea6de951bac69f605695c2fa3353b2 |
| 파일 분류 | code |
| 원본 크기/행 | 9,191 bytes / 260 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/47e083a23736a5ca3ebd.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CValueInputDialog | ClassDeclaration | 8–260 | CValueInputDialog: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _dataType | FieldDeclaration | L10–10 | Drilling.Common.Managers.EN_RECIPE_DATA_TYPE Drilling.UI.Popup.CValueInputDialog._dataType |
| _min | FieldDeclaration | L11–11 | double Drilling.UI.Popup.CValueInputDialog._min |
| _max | FieldDeclaration | L12–12 | double Drilling.UI.Popup.CValueInputDialog._max |
| _pairedCoordinates | FieldDeclaration | L13–13 | bool Drilling.UI.Popup.CValueInputDialog._pairedCoordinates |
| _keypadInput | FieldDeclaration | L14–14 | TextBox? Drilling.UI.Popup.CValueInputDialog._keypadInput |
| KeypadInput | PropertyDeclaration | L16–16 | TextBox Drilling.UI.Popup.CValueInputDialog.KeypadInput |
| .ctor | ConstructorDeclaration | L18–34 | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, Drilling.Common.Managers.EN_RECIPE_DATA_TYPE, double, double) |
| .ctor | ConstructorDeclaration | L36–51 | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, string) |
| XResultMm | PropertyDeclaration | L53–53 | double Drilling.UI.Popup.CValueInputDialog.XResultMm |
| YResultMm | PropertyDeclaration | L54–54 | double Drilling.UI.Popup.CValueInputDialog.YResultMm |
| ResultValue | PropertyDeclaration | L56–62 | string Drilling.UI.Popup.CValueInputDialog.ResultValue |
| get_ResultValue | GetAccessorDeclaration | L58–61 | string Drilling.UI.Popup.CValueInputDialog.ResultValue.get |
| BuildKeys | MethodDeclaration | L64–83 | void Drilling.UI.Popup.CValueInputDialog.BuildKeys() |
| KeyClick | MethodDeclaration | L85–103 | void Drilling.UI.Popup.CValueInputDialog.KeyClick(object, RoutedEventArgs) |
| SpaceClick | MethodDeclaration | L105–113 | void Drilling.UI.Popup.CValueInputDialog.SpaceClick(object, RoutedEventArgs) |
| BackClick | MethodDeclaration | L115–128 | void Drilling.UI.Popup.CValueInputDialog.BackClick(object, RoutedEventArgs) |
| ClearClick | MethodDeclaration | L130–133 | void Drilling.UI.Popup.CValueInputDialog.ClearClick(object, RoutedEventArgs) |
| ValueTextBoxPreviewTextInput | MethodDeclaration | L135–140 | void Drilling.UI.Popup.CValueInputDialog.ValueTextBoxPreviewTextInput(object, TextCompositionEventArgs) |
| ValueTextBoxPasting | MethodDeclaration | L142–151 | void Drilling.UI.Popup.CValueInputDialog.ValueTextBoxPasting(object, DataObjectPastingEventArgs) |
| CreateProspectiveValue | MethodDeclaration | L153–159 | string Drilling.UI.Popup.CValueInputDialog.CreateProspectiveValue(TextBox, string) |
| IsValidNumericInput | MethodDeclaration | L161–182 | bool Drilling.UI.Popup.CValueInputDialog.IsValidNumericInput(string) |
| CancelClick | MethodDeclaration | L184–187 | void Drilling.UI.Popup.CValueInputDialog.CancelClick(object, RoutedEventArgs) |
| WindowKeyDown | MethodDeclaration | L189–201 | void Drilling.UI.Popup.CValueInputDialog.WindowKeyDown(object, KeyEventArgs) |
| OkClick | MethodDeclaration | L203–208 | void Drilling.UI.Popup.CValueInputDialog.OkClick(object, RoutedEventArgs) |
| ValidateField | MethodDeclaration | L210–223 | bool Drilling.UI.Popup.CValueInputDialog.ValidateField(TextBox, string?) |
| Validate | MethodDeclaration | L225–248 | bool Drilling.UI.Popup.CValueInputDialog.Validate(string, out string) |
| ValidateRange | MethodDeclaration | L250–259 | bool Drilling.UI.Popup.CValueInputDialog.ValidateRange(double, out string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_dataType` · L10–10

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.EN_RECIPE_DATA_TYPE Drilling.UI.Popup.CValueInputDialog._dataType |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Managers.EN_RECIPE_DATA_TYPE |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_min` · L11–11

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Popup.CValueInputDialog._min |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_max` · L12–12

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Popup.CValueInputDialog._max |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pairedCoordinates` · L13–13

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CValueInputDialog._pairedCoordinates |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_keypadInput` · L14–14

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | TextBox? Drilling.UI.Popup.CValueInputDialog._keypadInput |
| 접근/수식자 | Private / private |
| 반환/값 타입 | TextBox? |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `KeypadInput` · L16–16

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | TextBox Drilling.UI.Popup.CValueInputDialog.KeypadInput |
| 접근/수식자 | Private / private |
| 반환/값 타입 | TextBox |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L18–34

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:18–34](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L18-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, Drilling.Common.Managers.EN_RECIPE_DATA_TYPE, double, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameter | string | None | False /  |
| value | string | None | False /  |
| dataType | Drilling.Common.Managers.EN_RECIPE_DATA_TYPE | None | False /  |
| min | double | None | False /  |
| max | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualView.xaml.cs:107–110](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualView.xaml.cs#L107-L110) | new CValueInputDialog | False |
| [Drilling.UI/Views/CMonitorView.xaml.cs:275–278](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CMonitorView.xaml.cs#L275-L278) | new CValueInputDialog | False |
| [Drilling.UI/Views/CMonitorView.xaml.cs:563–566](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CMonitorView.xaml.cs#L563-L566) | new CValueInputDialog | False |
| [Drilling.UI/Views/CRecipeView.xaml.cs:335–338](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CRecipeView.xaml.cs#L335-L338) | new CValueInputDialog | False |
| [Drilling.UI/Views/CSettingView.xaml.cs:69–72](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CSettingView.xaml.cs#L69-L72) | new CValueInputDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | InitializeComponent | unresolved | None |
| 26 | min.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 26 | max.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 27 | DataObject.AddPastingHandler | unresolved | None |
| 28 | BuildKeys | resolved | void Drilling.UI.Popup.CValueInputDialog.BuildKeys() · Drilling.UI/Popup/CValueInputDialog.xaml.cs:64 |
| 31 | ValueTextBox.Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 21 | assignment | 값을 대상에 대입합니다: _dataType = dataType |
| 22 | assignment | 값을 대상에 대입합니다: _min = min |
| 23 | assignment | 값을 대상에 대입합니다: _max = max |
| 24 | assignment | 값을 대상에 대입합니다: PromptText.Text = parameter |
| 25 | assignment | 값을 대상에 대입합니다: ValueTextBox.Text = value |
| 26 | assignment | 값을 대상에 대입합니다: RangeText.Text = dataType is EN_RECIPE_DATA_TYPE.Int or EN_RECIPE_DATA_TYPE.Double && max > min ? $"Range: {min.ToString(CultureInfo.InvariantCulture)} ~ {max.ToString(CultureInfo.InvariantCulture)}" : dataType == EN_RECIPE_DATA_T |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: min.ToString(CultureInfo.InvariantCulture) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: max.ToString(CultureInfo.InvariantCulture) |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: dataType is EN_RECIPE_DATA_TYPE.Int or EN_RECIPE_DATA_TYPE.Double && max > min ? $"Range: {min.ToString(CultureInfo.InvariantCulture)} ~ {max.ToString(CultureInfo.InvariantCulture)}" : dataType == EN_RECIPE_DATA_TYPE.String ? "Str |
| 26 | conditional-expression | 조건에 따라 결과식을 선택합니다: dataType == EN_RECIPE_DATA_TYPE.String ? "String input" : "Numeric input" |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DataObject.AddPastingHandler(ValueTextBox, ValueTextBoxPasting) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildKeys() |
| 29 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => { ValueTextBox.Focus(); ValueTextBox.CaretIndex = ValueTextBox.Text.Length; } |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueTextBox.Focus() |
| 32 | assignment | 값을 대상에 대입합니다: ValueTextBox.CaretIndex = ValueTextBox.Text.Length |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L36–51

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:36–51](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L36-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, string) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| prompt | string | None | False /  |
| x | string | None | False /  |
| y | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:113–116](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L113-L116) | new CValueInputDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 42 | new Thickness | unresolved | None |
| 43 | new Thickness | unresolved | None |
| 44 | new GridLength | unresolved | None |
| 48 | DataObject.AddPastingHandler | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | assignment | 값을 대상에 대입합니다: _pairedCoordinates = true |
| 40 | assignment | 값을 대상에 대입합니다: Title = "결과값 수기 입력" |
| 41 | assignment | 값을 대상에 대입합니다: XLabel.Visibility = Visibility.Visible |
| 42 | assignment | 값을 대상에 대입합니다: ValueTextBox.Margin = new Thickness(0, 4, 0, 8) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 4, 0, 8) |
| 43 | assignment | 값을 대상에 대입합니다: FirstInputPanel.Margin = new Thickness(0, 0, 6, 0) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 6, 0) |
| 44 | assignment | 값을 대상에 대입합니다: SecondInputColumn.Width = new GridLength(1, GridUnitType.Star) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(1, GridUnitType.Star) |
| 45 | assignment | 값을 대상에 대입합니다: SecondInputPanel.Visibility = Visibility.Visible |
| 46 | assignment | 값을 대상에 대입합니다: YValueTextBox.Text = y |
| 47 | assignment | 값을 대상에 대입합니다: RangeText.Visibility = Visibility.Collapsed |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DataObject.AddPastingHandler(YValueTextBox, ValueTextBoxPasting) |
| 49 | assignment | 값을 대상에 대입합니다: _keypadInput = ValueTextBox |
| 49 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ValueTextBox.GotKeyboardFocus += (_, _) => _keypadInput = ValueTextBox |
| 50 | assignment | 값을 대상에 대입합니다: _keypadInput = YValueTextBox |
| 50 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: YValueTextBox.GotKeyboardFocus += (_, _) => _keypadInput = YValueTextBox |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `XResultMm` · L53–53

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L53-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Popup.CValueInputDialog.XResultMm |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 53 | double.Parse | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(ValueTextBox.Text, CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `YResultMm` · L54–54

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:54–54](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L54-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Popup.CValueInputDialog.YResultMm |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 54 | double.Parse | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(YValueTextBox.Text, CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultValue` · L56–62

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:56–62](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L56-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CValueInputDialog.ResultValue |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultValue` · L58–61

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:58–61](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L58-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CValueInputDialog.ResultValue.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return ValueTextBox.Text; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildKeys` · L64–83

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:64–83](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L64-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.BuildKeys() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L28-L28) | BuildKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 70 | "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(value => value.ToString()).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 70 | "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<char>.Select<char, string>(System.Func<char, string>) |
| 70 | value.ToString | resolved · 동적 구현 선택 가능 | string char.ToString() |
| 74 | new Button | unresolved | None |
| 78 | FindResource | unresolved | None |
| 81 | KeyGrid.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 66 | local-declaration | 지역 변수를 선언합니다: var keys = _dataType switch { EN_RECIPE_DATA_TYPE.Int => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", "-"], EN_RECIPE_DATA_TYPE.Double => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", ".", "-"], _ => "1234567890QWERTYUI |
| 66 | switch-expression | 값별 결과식을 선택합니다: _dataType switch { EN_RECIPE_DATA_TYPE.Int => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", "-"], EN_RECIPE_DATA_TYPE.Double => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", ".", "-"], _ => "1234567890QWERTYUIOPASDFGHJKL |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: keys = _dataType switch { EN_RECIPE_DATA_TYPE.Int => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", "-"], EN_RECIPE_DATA_TYPE.Double => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", ".", "-"], _ => "1234567890QWERTYUIOPAS |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(value => value.ToString()).ToArray() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(value => value.ToString()) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString() |
| 71 | assignment | 값을 대상에 대입합니다: KeyGrid.Columns = _dataType == EN_RECIPE_DATA_TYPE.String ? 10 : 3 |
| 71 | conditional-expression | 조건에 따라 결과식을 선택합니다: _dataType == EN_RECIPE_DATA_TYPE.String ? 10 : 3 |
| 72 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") } |
| 74 | local-declaration | 지역 변수를 선언합니다: var button = new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") }; |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: button = new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") } |
| 76 | assignment | 값을 대상에 대입합니다: Content = key |
| 77 | assignment | 값을 대상에 대입합니다: Tag = key |
| 78 | assignment | 값을 대상에 대입합니다: Style = (Style)FindResource("KeyButton") |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("KeyButton") |
| 80 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: button.Click += KeyClick |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyGrid.Children.Add(button) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildKeys"]
 N0["L66 switch-expression"]
 M -->|포함| N0
 N1["L72 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `KeyClick` · L85–103

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:85–103](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L85-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.KeyClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | input.Text.StartsWith | unresolved | None |
| 97 | input.Text.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 87 | if | 조건에 따라 분기합니다: if (sender is not Button { Tag: string key }) |
| 88 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 89 | local-declaration | 지역 변수를 선언합니다: var input = KeypadInput; |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: input = KeypadInput |
| 90 | if | 조건에 따라 분기합니다: if (key == "-") |
| 92 | assignment | 값을 대상에 대입합니다: input.Text = input.Text.StartsWith('-') ? input.Text[1..] : $"-{input.Text}" |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.Text.StartsWith('-') |
| 92 | conditional-expression | 조건에 따라 결과식을 선택합니다: input.Text.StartsWith('-') ? input.Text[1..] : $"-{input.Text}" |
| 93 | assignment | 값을 대상에 대입합니다: input.CaretIndex = input.Text.Length |
| 94 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.Text.Contains('.') |
| 97 | if | 조건에 따라 분기합니다: if (key == "." && input.Text.Contains('.')) |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 99 | local-declaration | 지역 변수를 선언합니다: var insertionStart = input.SelectionStart; |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: insertionStart = input.SelectionStart |
| 100 | assignment | 값을 대상에 대입합니다: input.SelectedText = key |
| 101 | assignment | 값을 대상에 대입합니다: input.CaretIndex = insertionStart + key.Length |
| 102 | assignment | 값을 대상에 대입합니다: input.SelectionLength = 0 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["KeyClick"]
 N0["L87 if"]
 M -->|포함| N0
 N1["L90 if"]
 M -->|포함| N1
 N2["L97 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SpaceClick` · L105–113

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:105–113](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L105-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.SpaceClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 107 | if | 조건에 따라 분기합니다: if (_dataType != EN_RECIPE_DATA_TYPE.String) |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 109 | local-declaration | 지역 변수를 선언합니다: var insertionStart = ValueTextBox.SelectionStart; |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: insertionStart = ValueTextBox.SelectionStart |
| 110 | assignment | 값을 대상에 대입합니다: ValueTextBox.SelectedText = " " |
| 111 | assignment | 값을 대상에 대입합니다: ValueTextBox.CaretIndex = insertionStart + 1 |
| 112 | assignment | 값을 대상에 대입합니다: ValueTextBox.SelectionLength = 0 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SpaceClick"]
 N0["L107 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BackClick` · L115–128

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:115–128](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L115-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.BackClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 125 | input.Text.Remove | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | local-declaration | 지역 변수를 선언합니다: var input = KeypadInput; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: input = KeypadInput |
| 118 | if | 조건에 따라 분기합니다: if (input.SelectionLength > 0) |
| 120 | assignment | 값을 대상에 대입합니다: input.SelectedText = "" |
| 122 | else | 앞 조건이 거짓인 경로입니다: else |
| 122 | if | 조건에 따라 분기합니다: if (input.CaretIndex > 0) |
| 124 | local-declaration | 지역 변수를 선언합니다: var caretIndex = input.CaretIndex; |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: caretIndex = input.CaretIndex |
| 125 | assignment | 값을 대상에 대입합니다: input.Text = input.Text.Remove(caretIndex - 1, 1) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.Text.Remove(caretIndex - 1, 1) |
| 126 | assignment | 값을 대상에 대입합니다: input.CaretIndex = caretIndex - 1 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BackClick"]
 N0["L118 if"]
 M -->|포함| N0
 N1["L122 else"]
 N0 -->|포함| N1
 N2["L122 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearClick` · L130–133

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:130–133](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L130-L133)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.ClearClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 132 | KeypadInput.Clear | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeypadInput.Clear() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValueTextBoxPreviewTextInput` · L135–140

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:135–140](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L135-L140)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.ValueTextBoxPreviewTextInput(object, TextCompositionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | TextCompositionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 139 | IsValidNumericInput | resolved | bool Drilling.UI.Popup.CValueInputDialog.IsValidNumericInput(string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:161 |
| 139 | CreateProspectiveValue | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 137 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.String) |
| 138 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 139 | assignment | 값을 대상에 대입합니다: e.Handled = !IsValidNumericInput(CreateProspectiveValue((TextBox)sender, e.Text)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsValidNumericInput(CreateProspectiveValue((TextBox)sender, e.Text)) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateProspectiveValue((TextBox)sender, e.Text) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValueTextBoxPreviewTextInput"]
 N0["L137 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValueTextBoxPasting` · L142–151

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:142–151](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L142-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.ValueTextBoxPasting(object, DataObjectPastingEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | DataObjectPastingEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 146 | e.DataObject.GetDataPresent | unresolved | None |
| 146 | e.DataObject.GetData | unresolved | None |
| 147 | IsValidNumericInput | resolved | bool Drilling.UI.Popup.CValueInputDialog.IsValidNumericInput(string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:161 |
| 147 | CreateProspectiveValue | resolved | string Drilling.UI.Popup.CValueInputDialog.CreateProspectiveValue(TextBox, string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:153 |
| 149 | e.CancelCommand | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 144 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.String) |
| 145 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.DataObject.GetDataPresent(DataFormats.UnicodeText) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.DataObject.GetData(DataFormats.UnicodeText) |
| 146 | if | 조건에 따라 분기합니다: if (!e.DataObject.GetDataPresent(DataFormats.UnicodeText) &#124;&#124; e.DataObject.GetData(DataFormats.UnicodeText)is not string pastedText &#124;&#124; !IsValidNumericInput(CreateProspectiveValue((TextBox)sender, pastedText))) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsValidNumericInput(CreateProspectiveValue((TextBox)sender, pastedText)) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateProspectiveValue((TextBox)sender, pastedText) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.CancelCommand() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValueTextBoxPasting"]
 N0["L144 if"]
 M -->|포함| N0
 N1["L146 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateProspectiveValue` · L153–159

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:153–159](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L153-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CValueInputDialog.CreateProspectiveValue(TextBox, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| field | TextBox | None | False /  |
| input | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L147-L147) | CreateProspectiveValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 156 | Math.Clamp | candidate | OverloadResolutionFailure |
| 157 | Math.Clamp | candidate | OverloadResolutionFailure |
| 158 | text.Remove(start, length).Insert | unresolved | None |
| 158 | text.Remove | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 155 | local-declaration | 지역 변수를 선언합니다: var text = field.Text ?? ""; |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: text = field.Text ?? "" |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(field.SelectionStart, 0, text.Length) |
| 156 | local-declaration | 지역 변수를 선언합니다: var start = Math.Clamp(field.SelectionStart, 0, text.Length); |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: start = Math.Clamp(field.SelectionStart, 0, text.Length) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(field.SelectionLength, 0, text.Length - start) |
| 157 | local-declaration | 지역 변수를 선언합니다: var length = Math.Clamp(field.SelectionLength, 0, text.Length - start); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Clamp(field.SelectionLength, 0, text.Length - start) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Remove(start, length).Insert(start, input) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Remove(start, length) |
| 158 | return | 호출자에게 값 또는 제어를 반환합니다: return text.Remove(start, length).Insert(start, input); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsValidNumericInput` · L161–182

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:161–182](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L161-L182)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CValueInputDialog.IsValidNumericInput(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:139–139](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L139-L139) | IsValidNumericInput | False |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:147–147](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L147-L147) | IsValidNumericInput | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 168 | unsigned.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 174 | char.IsDigit | resolved | bool char.IsDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 163 | if | 조건에 따라 분기합니다: if (value.Length == 0 &#124;&#124; value == "-") |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 165 | conditional-expression | 조건에 따라 결과식을 선택합니다: value[0] == '-' ? value[1..] : value |
| 165 | local-declaration | 지역 변수를 선언합니다: var unsigned = value[0] == '-' ? value[1..] : value; |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: unsigned = value[0] == '-' ? value[1..] : value |
| 166 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.Int) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: unsigned.All(char.IsDigit) |
| 168 | return | 호출자에게 값 또는 제어를 반환합니다: return unsigned.Length > 0 && unsigned.All(char.IsDigit); |
| 171 | local-declaration | 지역 변수를 선언합니다: var decimalPointCount = 0; |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: decimalPointCount = 0 |
| 172 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in unsigned) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsDigit(character) |
| 174 | if | 조건에 따라 분기합니다: if (char.IsDigit(character)) |
| 175 | continue | 다음 반복으로 진행합니다: continue; |
| 176 | if | 조건에 따라 분기합니다: if (character == '.' && ++decimalPointCount == 1) |
| 177 | continue | 다음 반복으로 진행합니다: continue; |
| 178 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsValidNumericInput"]
 N0["L163 if"]
 M -->|포함| N0
 N1["L166 if"]
 M -->|포함| N1
 N2["L172 foreach"]
 M -->|포함| N2
 N3["L174 if"]
 N2 -->|포함| N3
 N4["L176 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelClick` · L184–187

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:184–187](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L184-L187)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.CancelClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | assignment | 값을 대상에 대입합니다: DialogResult = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WindowKeyDown` · L189–201

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:189–201](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L189-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.WindowKeyDown(object, KeyEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 194 | OkClick | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 191 | if | 조건에 따라 분기합니다: if (e.Key == Key.Enter) |
| 193 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OkClick(sender, e) |
| 196 | else | 앞 조건이 거짓인 경로입니다: else |
| 196 | if | 조건에 따라 분기합니다: if (e.Key == Key.Escape) |
| 198 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 199 | assignment | 값을 대상에 대입합니다: DialogResult = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WindowKeyDown"]
 N0["L191 if"]
 M -->|포함| N0
 N1["L196 else"]
 N0 -->|포함| N1
 N2["L196 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OkClick` · L203–208

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:203–208](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L203-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.OkClick(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 205 | ValidateField | candidate | OverloadResolutionFailure |
| 206 | ValidateField | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateField(ValueTextBox, _pairedCoordinates ? "X" : null) |
| 205 | conditional-expression | 조건에 따라 결과식을 선택합니다: _pairedCoordinates ? "X" : null |
| 205 | if | 조건에 따라 분기합니다: if (!ValidateField(ValueTextBox, _pairedCoordinates ? "X" : null) &#124;&#124; (_pairedCoordinates && !ValidateField(YValueTextBox, "Y"))) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateField(YValueTextBox, "Y") |
| 206 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 207 | assignment | 값을 대상에 대입합니다: DialogResult = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OkClick"]
 N0["L205 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateField` · L210–223

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:210–223](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L210-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CValueInputDialog.ValidateField(TextBox, string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| field | TextBox | None | False /  |
| axis | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 212 | field.Text.Trim | unresolved | None |
| 213 | Validate | candidate | OverloadResolutionFailure |
| 215 | MessageBox.Show | unresolved | None |
| 217 | field.Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Text.Trim() |
| 212 | local-declaration | 지역 변수를 선언합니다: var value = field.Text.Trim(); |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: value = field.Text.Trim() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Validate(value, out var error) |
| 213 | if | 조건에 따라 분기합니다: if (!Validate(value, out var error)) |
| 215 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis is null ? error : $"{axis} (mm)에 유효한 숫자를 입력해 주세요." |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(this, axis is null ? error : $"{axis} (mm)에 유효한 숫자를 입력해 주세요.", "입력값 오류", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Focus() |
| 217 | if | 조건에 따라 분기합니다: if (axis is not null) |
| 218 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 221 | assignment | 값을 대상에 대입합니다: field.Text = value |
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateField"]
 N0["L213 if"]
 M -->|포함| N0
 N1["L217 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Validate` · L225–248

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:225–248](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L225-L248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CValueInputDialog.Validate(string, out string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| error | string | Out | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 232 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 238 | ValidateRange | resolved | bool Drilling.UI.Popup.CValueInputDialog.ValidateRange(double, out string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:250 |
| 241 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 241 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 247 | ValidateRange | resolved | bool Drilling.UI.Popup.CValueInputDialog.ValidateRange(double, out string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:250 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 227 | assignment | 값을 대상에 대입합니다: error = "" |
| 228 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.String) |
| 229 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 230 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.Int) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed) |
| 232 | if | 조건에 따라 분기합니다: if (!long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed)) |
| 234 | assignment | 값을 대상에 대입합니다: error = "Enter a valid integer." |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateRange(parsed, out error) |
| 238 | return | 호출자에게 값 또는 제어를 반환합니다: return ValidateRange(parsed, out error); |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var number) |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(number) |
| 241 | if | 조건에 따라 분기합니다: if (!double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var number) &#124;&#124; !double.IsFinite(number)) |
| 243 | assignment | 값을 대상에 대입합니다: error = "Enter a valid number." |
| 244 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateRange(number, out error) |
| 247 | return | 호출자에게 값 또는 제어를 반환합니다: return ValidateRange(number, out error); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Validate"]
 N0["L228 if"]
 M -->|포함| N0
 N1["L230 if"]
 M -->|포함| N1
 N2["L232 if"]
 N1 -->|포함| N2
 N3["L241 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateRange` · L250–259

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:250–259](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L250-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CValueInputDialog.ValidateRange(double, out string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| error | string | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L238-L238) | ValidateRange | False |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L247-L247) | ValidateRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 257 | _min.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 257 | _max.ToString | resolved | string double.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 252 | assignment | 값을 대상에 대입합니다: error = "" |
| 255 | if | 조건에 따라 분기합니다: if (_max <= _min &#124;&#124; value >= _min && value <= _max) |
| 256 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 257 | assignment | 값을 대상에 대입합니다: error = $"Value must be between {_min.ToString(CultureInfo.InvariantCulture)} and {_max.ToString(CultureInfo.InvariantCulture)}." |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _min.ToString(CultureInfo.InvariantCulture) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _max.ToString(CultureInfo.InvariantCulture) |
| 258 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateRange"]
 N0["L255 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CValueInputDialog.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
