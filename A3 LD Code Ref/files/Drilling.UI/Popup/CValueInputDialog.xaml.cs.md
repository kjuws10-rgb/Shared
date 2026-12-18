# Drilling.UI/Popup/CValueInputDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 991dad9e6616b98db1f86be943c0aae412912ee02946f0cc45903a4f3e4c6324 |
| 파일 분류 | code |
| 원본 크기/행 | 9,519 bytes / 268 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/47e083a23736a5ca3ebd.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CValueInputDialog | ClassDeclaration | 8–268 | CValueInputDialog: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _dataType | FieldDeclaration | L10–10 | Drilling.Common.Managers.EN_RECIPE_DATA_TYPE Drilling.UI.Popup.CValueInputDialog._dataType |
| _min | FieldDeclaration | L11–11 | double Drilling.UI.Popup.CValueInputDialog._min |
| _max | FieldDeclaration | L12–12 | double Drilling.UI.Popup.CValueInputDialog._max |
| _pairedCoordinates | FieldDeclaration | L13–13 | bool Drilling.UI.Popup.CValueInputDialog._pairedCoordinates |
| _keypadInput | FieldDeclaration | L14–14 | TextBox? Drilling.UI.Popup.CValueInputDialog._keypadInput |
| KeypadInput | PropertyDeclaration | L16–16 | TextBox Drilling.UI.Popup.CValueInputDialog.KeypadInput |
| .ctor | ConstructorDeclaration | L18–40 | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, Drilling.Common.Managers.EN_RECIPE_DATA_TYPE, double, double) |
| .ctor | ConstructorDeclaration | L42–57 | Drilling.UI.Popup.CValueInputDialog.CValueInputDialog(string, string, string) |
| XResultMm | PropertyDeclaration | L59–59 | double Drilling.UI.Popup.CValueInputDialog.XResultMm |
| YResultMm | PropertyDeclaration | L60–60 | double Drilling.UI.Popup.CValueInputDialog.YResultMm |
| ResultValue | PropertyDeclaration | L62–68 | string Drilling.UI.Popup.CValueInputDialog.ResultValue |
| get_ResultValue | GetAccessorDeclaration | L64–67 | string Drilling.UI.Popup.CValueInputDialog.ResultValue.get |
| BuildKeys | MethodDeclaration | L70–89 | void Drilling.UI.Popup.CValueInputDialog.BuildKeys() |
| KeyClick | MethodDeclaration | L91–109 | void Drilling.UI.Popup.CValueInputDialog.KeyClick(object, RoutedEventArgs) |
| SpaceClick | MethodDeclaration | L111–119 | void Drilling.UI.Popup.CValueInputDialog.SpaceClick(object, RoutedEventArgs) |
| BackClick | MethodDeclaration | L121–134 | void Drilling.UI.Popup.CValueInputDialog.BackClick(object, RoutedEventArgs) |
| ClearClick | MethodDeclaration | L136–139 | void Drilling.UI.Popup.CValueInputDialog.ClearClick(object, RoutedEventArgs) |
| ValueTextBoxPreviewTextInput | MethodDeclaration | L141–146 | void Drilling.UI.Popup.CValueInputDialog.ValueTextBoxPreviewTextInput(object, TextCompositionEventArgs) |
| ValueTextBoxPasting | MethodDeclaration | L148–157 | void Drilling.UI.Popup.CValueInputDialog.ValueTextBoxPasting(object, DataObjectPastingEventArgs) |
| CreateProspectiveValue | MethodDeclaration | L159–165 | string Drilling.UI.Popup.CValueInputDialog.CreateProspectiveValue(TextBox, string) |
| IsValidNumericInput | MethodDeclaration | L167–188 | bool Drilling.UI.Popup.CValueInputDialog.IsValidNumericInput(string) |
| CancelClick | MethodDeclaration | L190–193 | void Drilling.UI.Popup.CValueInputDialog.CancelClick(object, RoutedEventArgs) |
| WindowKeyDown | MethodDeclaration | L195–207 | void Drilling.UI.Popup.CValueInputDialog.WindowKeyDown(object, KeyEventArgs) |
| OkClick | MethodDeclaration | L209–214 | void Drilling.UI.Popup.CValueInputDialog.OkClick(object, RoutedEventArgs) |
| ValidateField | MethodDeclaration | L216–229 | bool Drilling.UI.Popup.CValueInputDialog.ValidateField(TextBox, string?) |
| Validate | MethodDeclaration | L231–254 | bool Drilling.UI.Popup.CValueInputDialog.Validate(string, out string) |
| ValidateRange | MethodDeclaration | L256–267 | bool Drilling.UI.Popup.CValueInputDialog.ValidateRange(double, out string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_dataType` · L10–10

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Managers.EN_RECIPE_DATA_TYPE Drilling.UI.Popup.CValueInputDialog._dataType |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Managers.EN_RECIPE_DATA_TYPE |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_min` · L11–11

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Popup.CValueInputDialog._min |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_max` · L12–12

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Popup.CValueInputDialog._max |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pairedCoordinates` · L13–13

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CValueInputDialog._pairedCoordinates |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_keypadInput` · L14–14

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | TextBox? Drilling.UI.Popup.CValueInputDialog._keypadInput |
| 접근/수식자 | Private / private |
| 반환/값 타입 | TextBox? |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `KeypadInput` · L16–16

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | TextBox Drilling.UI.Popup.CValueInputDialog.KeypadInput |
| 접근/수식자 | Private / private |
| 반환/값 타입 | TextBox |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L18–40

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:18–40](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L18-L40)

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
| [Drilling.UI/Views/CManualView.xaml.cs:107–110](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualView.xaml.cs#L107-L110) | new CValueInputDialog | False |
| [Drilling.UI/Views/CMonitorView.xaml.cs:276–279](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CMonitorView.xaml.cs#L276-L279) | new CValueInputDialog | False |
| [Drilling.UI/Views/CMonitorView.xaml.cs:575–578](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CMonitorView.xaml.cs#L575-L578) | new CValueInputDialog | False |
| [Drilling.UI/Views/CRecipeView.xaml.cs:335–338](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CRecipeView.xaml.cs#L335-L338) | new CValueInputDialog | False |
| [Drilling.UI/Views/CSettingView.xaml.cs:69–72](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CSettingView.xaml.cs#L69-L72) | new CValueInputDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | InitializeComponent | unresolved | None |
| 29 | min.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 30 | min.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 30 | max.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 33 | DataObject.AddPastingHandler | unresolved | None |
| 34 | BuildKeys | resolved | void Drilling.UI.Popup.CValueInputDialog.BuildKeys() · Drilling.UI/Popup/CValueInputDialog.xaml.cs:70 |
| 37 | ValueTextBox.Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 21 | assignment | 값을 대상에 대입합니다: _dataType = dataType |
| 22 | assignment | 값을 대상에 대입합니다: _min = min |
| 23 | assignment | 값을 대상에 대입합니다: _max = max |
| 24 | assignment | 값을 대상에 대입합니다: PromptText.Text = parameter |
| 25 | assignment | 값을 대상에 대입합니다: ValueTextBox.Text = value |
| 26 | assignment | 값을 대상에 대입합니다: RangeText.Text = dataType switch { EN_RECIPE_DATA_TYPE.String => "String input", EN_RECIPE_DATA_TYPE.Double when max == double.MaxValue => $"{min.ToString(CultureInfo.InvariantCulture)} 이상", EN_RECIPE_DATA_TYPE.Int or EN_RECIPE_DA |
| 26 | switch-expression | 값별 결과식을 선택합니다: dataType switch { EN_RECIPE_DATA_TYPE.String => "String input", EN_RECIPE_DATA_TYPE.Double when max == double.MaxValue => $"{min.ToString(CultureInfo.InvariantCulture)} 이상", EN_RECIPE_DATA_TYPE.Int or EN_RECIPE_DATA_TYPE.Double wh |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: min.ToString(CultureInfo.InvariantCulture) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: min.ToString(CultureInfo.InvariantCulture) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: max.ToString(CultureInfo.InvariantCulture) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DataObject.AddPastingHandler(ValueTextBox, ValueTextBoxPasting) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildKeys() |
| 35 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => { ValueTextBox.Focus(); ValueTextBox.CaretIndex = ValueTextBox.Text.Length; } |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValueTextBox.Focus() |
| 38 | assignment | 값을 대상에 대입합니다: ValueTextBox.CaretIndex = ValueTextBox.Text.Length |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L26 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L42–57

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:42–57](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L42-L57)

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
| [Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs:189–192](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Views/CManualInspectionSampleView.ResultOperations.cs#L189-L192) | new CValueInputDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 48 | new Thickness | unresolved | None |
| 49 | new Thickness | unresolved | None |
| 50 | new GridLength | unresolved | None |
| 54 | DataObject.AddPastingHandler | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 45 | assignment | 값을 대상에 대입합니다: _pairedCoordinates = true |
| 46 | assignment | 값을 대상에 대입합니다: Title = "결과값 수기 입력" |
| 47 | assignment | 값을 대상에 대입합니다: XLabel.Visibility = Visibility.Visible |
| 48 | assignment | 값을 대상에 대입합니다: ValueTextBox.Margin = new Thickness(0, 4, 0, 8) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 4, 0, 8) |
| 49 | assignment | 값을 대상에 대입합니다: FirstInputPanel.Margin = new Thickness(0, 0, 6, 0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(0, 0, 6, 0) |
| 50 | assignment | 값을 대상에 대입합니다: SecondInputColumn.Width = new GridLength(1, GridUnitType.Star) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new GridLength(1, GridUnitType.Star) |
| 51 | assignment | 값을 대상에 대입합니다: SecondInputPanel.Visibility = Visibility.Visible |
| 52 | assignment | 값을 대상에 대입합니다: YValueTextBox.Text = y |
| 53 | assignment | 값을 대상에 대입합니다: RangeText.Visibility = Visibility.Collapsed |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DataObject.AddPastingHandler(YValueTextBox, ValueTextBoxPasting) |
| 55 | assignment | 값을 대상에 대입합니다: _keypadInput = ValueTextBox |
| 55 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: ValueTextBox.GotKeyboardFocus += (_, _) => _keypadInput = ValueTextBox |
| 56 | assignment | 값을 대상에 대입합니다: _keypadInput = YValueTextBox |
| 56 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: YValueTextBox.GotKeyboardFocus += (_, _) => _keypadInput = YValueTextBox |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `XResultMm` · L59–59

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L59-L59)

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
| 59 | double.Parse | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(ValueTextBox.Text, CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `YResultMm` · L60–60

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L60-L60)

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
| 60 | double.Parse | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(YValueTextBox.Text, CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultValue` · L62–68

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:62–68](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L62-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CValueInputDialog.ResultValue |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultValue` · L64–67

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:64–67](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L64-L67)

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
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return ValueTextBox.Text; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildKeys` · L70–89

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:70–89](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L70-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CValueInputDialog.BuildKeys() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CValueInputDialog.xaml.cs:178:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L34-L34) | BuildKeys | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 76 | "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(value => value.ToString()).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 76 | "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<char>.Select<char, string>(System.Func<char, string>) |
| 76 | value.ToString | resolved · 동적 구현 선택 가능 | string char.ToString() |
| 80 | new Button | unresolved | None |
| 84 | FindResource | unresolved | None |
| 87 | KeyGrid.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | local-declaration | 지역 변수를 선언합니다: var keys = _dataType switch { EN_RECIPE_DATA_TYPE.Int => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", "-"], EN_RECIPE_DATA_TYPE.Double => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", ".", "-"], _ => "1234567890QWERTYUI |
| 72 | switch-expression | 값별 결과식을 선택합니다: _dataType switch { EN_RECIPE_DATA_TYPE.Int => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", "-"], EN_RECIPE_DATA_TYPE.Double => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", ".", "-"], _ => "1234567890QWERTYUIOPASDFGHJKL |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: keys = _dataType switch { EN_RECIPE_DATA_TYPE.Int => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", "-"], EN_RECIPE_DATA_TYPE.Double => ["7", "8", "9", "4", "5", "6", "1", "2", "3", "0", ".", "-"], _ => "1234567890QWERTYUIOPAS |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(value => value.ToString()).ToArray() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: "1234567890QWERTYUIOPASDFGHJKLZXCVBNM_-./:".Select(value => value.ToString()) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString() |
| 77 | assignment | 값을 대상에 대입합니다: KeyGrid.Columns = _dataType == EN_RECIPE_DATA_TYPE.String ? 10 : 3 |
| 77 | conditional-expression | 조건에 따라 결과식을 선택합니다: _dataType == EN_RECIPE_DATA_TYPE.String ? 10 : 3 |
| 78 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") } |
| 80 | local-declaration | 지역 변수를 선언합니다: var button = new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") }; |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: button = new Button { Content = key, Tag = key, Style = (Style)FindResource("KeyButton") } |
| 82 | assignment | 값을 대상에 대입합니다: Content = key |
| 83 | assignment | 값을 대상에 대입합니다: Tag = key |
| 84 | assignment | 값을 대상에 대입합니다: Style = (Style)FindResource("KeyButton") |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("KeyButton") |
| 86 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: button.Click += KeyClick |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeyGrid.Children.Add(button) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildKeys"]
 N0["L72 switch-expression"]
 M -->|포함| N0
 N1["L78 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `KeyClick` · L91–109

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:91–109](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L91-L109)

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
| 98 | input.Text.StartsWith | unresolved | None |
| 103 | input.Text.Contains | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | if | 조건에 따라 분기합니다: if (sender is not Button { Tag: string key }) |
| 94 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 95 | local-declaration | 지역 변수를 선언합니다: var input = KeypadInput; |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: input = KeypadInput |
| 96 | if | 조건에 따라 분기합니다: if (key == "-") |
| 98 | assignment | 값을 대상에 대입합니다: input.Text = input.Text.StartsWith('-') ? input.Text[1..] : $"-{input.Text}" |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.Text.StartsWith('-') |
| 98 | conditional-expression | 조건에 따라 결과식을 선택합니다: input.Text.StartsWith('-') ? input.Text[1..] : $"-{input.Text}" |
| 99 | assignment | 값을 대상에 대입합니다: input.CaretIndex = input.Text.Length |
| 100 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.Text.Contains('.') |
| 103 | if | 조건에 따라 분기합니다: if (key == "." && input.Text.Contains('.')) |
| 104 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 105 | local-declaration | 지역 변수를 선언합니다: var insertionStart = input.SelectionStart; |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: insertionStart = input.SelectionStart |
| 106 | assignment | 값을 대상에 대입합니다: input.SelectedText = key |
| 107 | assignment | 값을 대상에 대입합니다: input.CaretIndex = insertionStart + key.Length |
| 108 | assignment | 값을 대상에 대입합니다: input.SelectionLength = 0 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["KeyClick"]
 N0["L93 if"]
 M -->|포함| N0
 N1["L96 if"]
 M -->|포함| N1
 N2["L103 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SpaceClick` · L111–119

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:111–119](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L111-L119)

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
| 113 | if | 조건에 따라 분기합니다: if (_dataType != EN_RECIPE_DATA_TYPE.String) |
| 114 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 115 | local-declaration | 지역 변수를 선언합니다: var insertionStart = ValueTextBox.SelectionStart; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: insertionStart = ValueTextBox.SelectionStart |
| 116 | assignment | 값을 대상에 대입합니다: ValueTextBox.SelectedText = " " |
| 117 | assignment | 값을 대상에 대입합니다: ValueTextBox.CaretIndex = insertionStart + 1 |
| 118 | assignment | 값을 대상에 대입합니다: ValueTextBox.SelectionLength = 0 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SpaceClick"]
 N0["L113 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BackClick` · L121–134

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:121–134](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L121-L134)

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
| 131 | input.Text.Remove | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 123 | local-declaration | 지역 변수를 선언합니다: var input = KeypadInput; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: input = KeypadInput |
| 124 | if | 조건에 따라 분기합니다: if (input.SelectionLength > 0) |
| 126 | assignment | 값을 대상에 대입합니다: input.SelectedText = "" |
| 128 | else | 앞 조건이 거짓인 경로입니다: else |
| 128 | if | 조건에 따라 분기합니다: if (input.CaretIndex > 0) |
| 130 | local-declaration | 지역 변수를 선언합니다: var caretIndex = input.CaretIndex; |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: caretIndex = input.CaretIndex |
| 131 | assignment | 값을 대상에 대입합니다: input.Text = input.Text.Remove(caretIndex - 1, 1) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: input.Text.Remove(caretIndex - 1, 1) |
| 132 | assignment | 값을 대상에 대입합니다: input.CaretIndex = caretIndex - 1 |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BackClick"]
 N0["L124 if"]
 M -->|포함| N0
 N1["L128 else"]
 N0 -->|포함| N1
 N2["L128 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClearClick` · L136–139

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:136–139](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L136-L139)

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
| 138 | KeypadInput.Clear | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: KeypadInput.Clear() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValueTextBoxPreviewTextInput` · L141–146

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:141–146](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L141-L146)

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
| 145 | IsValidNumericInput | resolved | bool Drilling.UI.Popup.CValueInputDialog.IsValidNumericInput(string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:167 |
| 145 | CreateProspectiveValue | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 143 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.String) |
| 144 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 145 | assignment | 값을 대상에 대입합니다: e.Handled = !IsValidNumericInput(CreateProspectiveValue((TextBox)sender, e.Text)) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsValidNumericInput(CreateProspectiveValue((TextBox)sender, e.Text)) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateProspectiveValue((TextBox)sender, e.Text) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValueTextBoxPreviewTextInput"]
 N0["L143 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValueTextBoxPasting` · L148–157

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:148–157](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L148-L157)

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
| 152 | e.DataObject.GetDataPresent | unresolved | None |
| 152 | e.DataObject.GetData | unresolved | None |
| 153 | IsValidNumericInput | resolved | bool Drilling.UI.Popup.CValueInputDialog.IsValidNumericInput(string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:167 |
| 153 | CreateProspectiveValue | resolved | string Drilling.UI.Popup.CValueInputDialog.CreateProspectiveValue(TextBox, string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:159 |
| 155 | e.CancelCommand | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 150 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.String) |
| 151 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.DataObject.GetDataPresent(DataFormats.UnicodeText) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.DataObject.GetData(DataFormats.UnicodeText) |
| 152 | if | 조건에 따라 분기합니다: if (!e.DataObject.GetDataPresent(DataFormats.UnicodeText) &#124;&#124; e.DataObject.GetData(DataFormats.UnicodeText)is not string pastedText &#124;&#124; !IsValidNumericInput(CreateProspectiveValue((TextBox)sender, pastedText))) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsValidNumericInput(CreateProspectiveValue((TextBox)sender, pastedText)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateProspectiveValue((TextBox)sender, pastedText) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.CancelCommand() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValueTextBoxPasting"]
 N0["L150 if"]
 M -->|포함| N0
 N1["L152 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateProspectiveValue` · L159–165

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:159–165](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L159-L165)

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
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L153-L153) | CreateProspectiveValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 162 | Math.Clamp | candidate | OverloadResolutionFailure |
| 163 | Math.Clamp | candidate | OverloadResolutionFailure |
| 164 | text.Remove(start, length).Insert | unresolved | None |
| 164 | text.Remove | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | local-declaration | 지역 변수를 선언합니다: var text = field.Text ?? ""; |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: text = field.Text ?? "" |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(field.SelectionStart, 0, text.Length) |
| 162 | local-declaration | 지역 변수를 선언합니다: var start = Math.Clamp(field.SelectionStart, 0, text.Length); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: start = Math.Clamp(field.SelectionStart, 0, text.Length) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(field.SelectionLength, 0, text.Length - start) |
| 163 | local-declaration | 지역 변수를 선언합니다: var length = Math.Clamp(field.SelectionLength, 0, text.Length - start); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Clamp(field.SelectionLength, 0, text.Length - start) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Remove(start, length).Insert(start, input) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Remove(start, length) |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return text.Remove(start, length).Insert(start, input); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsValidNumericInput` · L167–188

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:167–188](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L167-L188)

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
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L145-L145) | IsValidNumericInput | False |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:153–153](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L153-L153) | IsValidNumericInput | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 174 | unsigned.All | resolved | bool System.Collections.Generic.IEnumerable<char>.All<char>(System.Func<char, bool>) |
| 180 | char.IsDigit | resolved | bool char.IsDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | if | 조건에 따라 분기합니다: if (value.Length == 0 &#124;&#124; value == "-") |
| 170 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 171 | conditional-expression | 조건에 따라 결과식을 선택합니다: value[0] == '-' ? value[1..] : value |
| 171 | local-declaration | 지역 변수를 선언합니다: var unsigned = value[0] == '-' ? value[1..] : value; |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: unsigned = value[0] == '-' ? value[1..] : value |
| 172 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.Int) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: unsigned.All(char.IsDigit) |
| 174 | return | 호출자에게 값 또는 제어를 반환합니다: return unsigned.Length > 0 && unsigned.All(char.IsDigit); |
| 177 | local-declaration | 지역 변수를 선언합니다: var decimalPointCount = 0; |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: decimalPointCount = 0 |
| 178 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in unsigned) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsDigit(character) |
| 180 | if | 조건에 따라 분기합니다: if (char.IsDigit(character)) |
| 181 | continue | 다음 반복으로 진행합니다: continue; |
| 182 | if | 조건에 따라 분기합니다: if (character == '.' && ++decimalPointCount == 1) |
| 183 | continue | 다음 반복으로 진행합니다: continue; |
| 184 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 187 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsValidNumericInput"]
 N0["L169 if"]
 M -->|포함| N0
 N1["L172 if"]
 M -->|포함| N1
 N2["L178 foreach"]
 M -->|포함| N2
 N3["L180 if"]
 N2 -->|포함| N3
 N4["L182 if"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CancelClick` · L190–193

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:190–193](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L190-L193)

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
| 192 | assignment | 값을 대상에 대입합니다: DialogResult = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WindowKeyDown` · L195–207

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:195–207](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L195-L207)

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
| 200 | OkClick | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 197 | if | 조건에 따라 분기합니다: if (e.Key == Key.Enter) |
| 199 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OkClick(sender, e) |
| 202 | else | 앞 조건이 거짓인 경로입니다: else |
| 202 | if | 조건에 따라 분기합니다: if (e.Key == Key.Escape) |
| 204 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 205 | assignment | 값을 대상에 대입합니다: DialogResult = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WindowKeyDown"]
 N0["L197 if"]
 M -->|포함| N0
 N1["L202 else"]
 N0 -->|포함| N1
 N2["L202 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OkClick` · L209–214

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:209–214](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L209-L214)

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
| 211 | ValidateField | candidate | OverloadResolutionFailure |
| 212 | ValidateField | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateField(ValueTextBox, _pairedCoordinates ? "X" : null) |
| 211 | conditional-expression | 조건에 따라 결과식을 선택합니다: _pairedCoordinates ? "X" : null |
| 211 | if | 조건에 따라 분기합니다: if (!ValidateField(ValueTextBox, _pairedCoordinates ? "X" : null) &#124;&#124; (_pairedCoordinates && !ValidateField(YValueTextBox, "Y"))) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateField(YValueTextBox, "Y") |
| 212 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 213 | assignment | 값을 대상에 대입합니다: DialogResult = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OkClick"]
 N0["L211 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateField` · L216–229

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:216–229](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L216-L229)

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
| 218 | field.Text.Trim | unresolved | None |
| 219 | Validate | candidate | OverloadResolutionFailure |
| 221 | MessageBox.Show | unresolved | None |
| 223 | field.Focus | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Text.Trim() |
| 218 | local-declaration | 지역 변수를 선언합니다: var value = field.Text.Trim(); |
| 218 | variable-initializer | 변수의 초기값을 지정합니다: value = field.Text.Trim() |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Validate(value, out var error) |
| 219 | if | 조건에 따라 분기합니다: if (!Validate(value, out var error)) |
| 221 | conditional-expression | 조건에 따라 결과식을 선택합니다: axis is null ? error : $"{axis} (mm)에 유효한 숫자를 입력해 주세요." |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(this, axis is null ? error : $"{axis} (mm)에 유효한 숫자를 입력해 주세요.", "입력값 오류", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Focus() |
| 223 | if | 조건에 따라 분기합니다: if (axis is not null) |
| 224 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 227 | assignment | 값을 대상에 대입합니다: field.Text = value |
| 228 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateField"]
 N0["L219 if"]
 M -->|포함| N0
 N1["L223 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Validate` · L231–254

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:231–254](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L231-L254)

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
| 238 | long.TryParse | resolved | bool long.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out long) |
| 244 | ValidateRange | resolved | bool Drilling.UI.Popup.CValueInputDialog.ValidateRange(double, out string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:256 |
| 247 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 247 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 253 | ValidateRange | resolved | bool Drilling.UI.Popup.CValueInputDialog.ValidateRange(double, out string) · Drilling.UI/Popup/CValueInputDialog.xaml.cs:256 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 233 | assignment | 값을 대상에 대입합니다: error = "" |
| 234 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.String) |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 236 | if | 조건에 따라 분기합니다: if (_dataType == EN_RECIPE_DATA_TYPE.Int) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed) |
| 238 | if | 조건에 따라 분기합니다: if (!long.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed)) |
| 240 | assignment | 값을 대상에 대입합니다: error = "Enter a valid integer." |
| 241 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateRange(parsed, out error) |
| 244 | return | 호출자에게 값 또는 제어를 반환합니다: return ValidateRange(parsed, out error); |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var number) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(number) |
| 247 | if | 조건에 따라 분기합니다: if (!double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var number) &#124;&#124; !double.IsFinite(number)) |
| 249 | assignment | 값을 대상에 대입합니다: error = "Enter a valid number." |
| 250 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateRange(number, out error) |
| 253 | return | 호출자에게 값 또는 제어를 반환합니다: return ValidateRange(number, out error); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Validate"]
 N0["L234 if"]
 M -->|포함| N0
 N1["L236 if"]
 M -->|포함| N1
 N2["L238 if"]
 N1 -->|포함| N2
 N3["L247 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateRange` · L256–267

[Drilling.UI/Popup/CValueInputDialog.xaml.cs:256–267](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L256-L267)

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
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L244-L244) | ValidateRange | False |
| [Drilling.UI/Popup/CValueInputDialog.xaml.cs:253–253](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Popup/CValueInputDialog.xaml.cs#L253-L253) | ValidateRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 264 | _min.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 265 | _min.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 265 | _max.ToString | resolved | string double.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 258 | assignment | 값을 대상에 대입합니다: error = "" |
| 261 | if | 조건에 따라 분기합니다: if (_max <= _min &#124;&#124; value >= _min && value <= _max) |
| 262 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 263 | assignment | 값을 대상에 대입합니다: error = _max == double.MaxValue ? $"{_min.ToString(CultureInfo.InvariantCulture)} 이상의 값을 입력해 주세요." : $"Value must be between {_min.ToString(CultureInfo.InvariantCulture)} and {_max.ToString(CultureInfo.InvariantCulture)}." |
| 263 | conditional-expression | 조건에 따라 결과식을 선택합니다: _max == double.MaxValue ? $"{_min.ToString(CultureInfo.InvariantCulture)} 이상의 값을 입력해 주세요." : $"Value must be between {_min.ToString(CultureInfo.InvariantCulture)} and {_max.ToString(CultureInfo.InvariantCulture)}." |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _min.ToString(CultureInfo.InvariantCulture) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _min.ToString(CultureInfo.InvariantCulture) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _max.ToString(CultureInfo.InvariantCulture) |
| 266 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateRange"]
 N0["L261 if"]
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
