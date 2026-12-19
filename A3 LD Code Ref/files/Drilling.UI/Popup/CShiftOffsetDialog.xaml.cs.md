# Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 708a13c6dfeb7dd58f3296a4562ed18962a85c8529193b90f2d7568233ca2a04 |
| 파일 분류 | code |
| 원본 크기/행 | 20,537 bytes / 520 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/b2d81a77ab8902e54228.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CShiftOffsetDialog | ClassDeclaration | 11–518 | CShiftOffsetDialog: Window |
| ST_SHIFT_OFFSET_HEAD_ROW | RecordDeclaration | 520–520 | ST_SHIFT_OFFSET_HEAD_ROW |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _headRowsProvider | FieldDeclaration | L13–13 | System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>> Drilling.UI.Popup.CShiftOffsetDialog._headRowsProvider |
| _validateApply | FieldDeclaration | L14–14 | System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>> Drilling.UI.Popup.CShiftOffsetDialog._validateApply |
| _lifetime | FieldDeclaration | L15–15 | System.Threading.CancellationTokenSource Drilling.UI.Popup.CShiftOffsetDialog._lifetime |
| _range | FieldDeclaration | L16–16 | double? Drilling.UI.Popup.CShiftOffsetDialog._range |
| _totalProvider | FieldDeclaration | L17–17 | System.Func<bool, double, double, (double X, double Y)> Drilling.UI.Popup.CShiftOffsetDialog._totalProvider |
| _isLoading | FieldDeclaration | L18–18 | bool Drilling.UI.Popup.CShiftOffsetDialog._isLoading |
| _ready | FieldDeclaration | L19–19 | bool Drilling.UI.Popup.CShiftOffsetDialog._ready |
| .ctor | ConstructorDeclaration | L20–28 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, string?>, double?) |
| .ctor | ConstructorDeclaration | L30–37 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, string?>, double?, bool, System.Func<bool, double, double, (double X, double Y)>) |
| .ctor | ConstructorDeclaration | L39–48 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>>, double?, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>?) |
| .ctor | ConstructorDeclaration | L50–108 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>>, double?, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>?, bool, System.Func<bool, double, double, (double X, double Y)>?) |
| OnLoaded | LocalFunctionStatement | L78–107 | void OnLoaded(object, RoutedEventArgs) |
| OnClosed | MethodDeclaration | L110–115 | void Drilling.UI.Popup.CShiftOffsetDialog.OnClosed(System.EventArgs) |
| ResultIsRelative | PropertyDeclaration | L117–117 | bool Drilling.UI.Popup.CShiftOffsetDialog.ResultIsRelative |
| get_ResultIsRelative | GetAccessorDeclaration | L117–117 | bool Drilling.UI.Popup.CShiftOffsetDialog.ResultIsRelative.get |
| set_ResultIsRelative | SetAccessorDeclaration | L117–117 | void Drilling.UI.Popup.CShiftOffsetDialog.ResultIsRelative.set |
| ResultShiftOffsetX | PropertyDeclaration | L118–118 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetX |
| get_ResultShiftOffsetX | GetAccessorDeclaration | L118–118 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetX.get |
| set_ResultShiftOffsetX | SetAccessorDeclaration | L118–118 | void Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetX.set |
| ResultShiftOffsetY | PropertyDeclaration | L119–119 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetY |
| get_ResultShiftOffsetY | GetAccessorDeclaration | L119–119 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetY.get |
| set_ResultShiftOffsetY | SetAccessorDeclaration | L119–119 | void Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetY.set |
| ShowRange | MethodDeclaration | L121–153 | void Drilling.UI.Popup.CShiftOffsetDialog.ShowRange(double?) |
| Limit | LocalFunctionStatement | L123–128 | Run Limit(string) |
| OnShiftInputChanged | MethodDeclaration | L155–163 | void Drilling.UI.Popup.CShiftOffsetDialog.OnShiftInputChanged(object, TextChangedEventArgs) |
| OnShiftModeChanged | MethodDeclaration | L165–165 | void Drilling.UI.Popup.CShiftOffsetDialog.OnShiftModeChanged(object, RoutedEventArgs) |
| RefreshPreview | MethodDeclaration | L167–194 | void Drilling.UI.Popup.CShiftOffsetDialog.RefreshPreview() |
| TryResolveTotal | MethodDeclaration | L196–217 | bool Drilling.UI.Popup.CShiftOffsetDialog.TryResolveTotal(bool, double, double, out double, out double, out string) |
| ShowPreviewError | MethodDeclaration | L219–226 | void Drilling.UI.Popup.CShiftOffsetDialog.ShowPreviewError(string) |
| TryReadInputs | MethodDeclaration | L228–252 | bool Drilling.UI.Popup.CShiftOffsetDialog.TryReadInputs(out double, out double, out string) |
| RoundForApply | MethodDeclaration | L254–254 | double Drilling.UI.Popup.CShiftOffsetDialog.RoundForApply(double) |
| GetRangeError | MethodDeclaration | L257–259 | string? Drilling.UI.Popup.CShiftOffsetDialog.GetRangeError(double, double) |
| TryParseFinite | MethodDeclaration | L261–264 | bool Drilling.UI.Popup.CShiftOffsetDialog.TryParseFinite(string?, out double) |
| DrawPreview | MethodDeclaration | L266–319 | void Drilling.UI.Popup.CShiftOffsetDialog.DrawPreview(double, double, bool) |
| AddPoint | MethodDeclaration | L321–334 | void Drilling.UI.Popup.CShiftOffsetDialog.AddPoint(double, double, double, Brush, Brush, double) |
| AddLine | MethodDeclaration | L336–339 | void Drilling.UI.Popup.CShiftOffsetDialog.AddLine(double, double, double, double, Brush, double) |
| AddArrow | MethodDeclaration | L341–355 | void Drilling.UI.Popup.CShiftOffsetDialog.AddArrow(double, double, double, double, Brush) |
| AddText | MethodDeclaration | L357–369 | void Drilling.UI.Popup.CShiftOffsetDialog.AddText(string, double, double, Brush) |
| NumericTextBoxPreviewTextInput | MethodDeclaration | L371–379 | void Drilling.UI.Popup.CShiftOffsetDialog.NumericTextBoxPreviewTextInput(object, TextCompositionEventArgs) |
| NumericTextBoxPasting | MethodDeclaration | L381–387 | void Drilling.UI.Popup.CShiftOffsetDialog.NumericTextBoxPasting(object, DataObjectPastingEventArgs) |
| CanEnterValue | MethodDeclaration | L389–407 | bool Drilling.UI.Popup.CShiftOffsetDialog.CanEnterValue(TextBox, string) |
| CreateProspectiveValue | MethodDeclaration | L409–415 | string Drilling.UI.Popup.CShiftOffsetDialog.CreateProspectiveValue(TextBox, string) |
| IsValidNumericInput | MethodDeclaration | L417–442 | bool Drilling.UI.Popup.CShiftOffsetDialog.IsValidNumericInput(string) |
| OnApplyClicked | MethodDeclaration | L444–498 | void Drilling.UI.Popup.CShiftOffsetDialog.OnApplyClicked(object, RoutedEventArgs) |
| OnCloseClicked | MethodDeclaration | L500–503 | void Drilling.UI.Popup.CShiftOffsetDialog.OnCloseClicked(object, RoutedEventArgs) |
| WindowKeyDown | MethodDeclaration | L505–512 | void Drilling.UI.Popup.CShiftOffsetDialog.WindowKeyDown(object, KeyEventArgs) |
| Format | MethodDeclaration | L514–517 | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_headRowsProvider` · L13–13

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>> Drilling.UI.Popup.CShiftOffsetDialog._headRowsProvider |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>> |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_validateApply` · L14–14

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>> Drilling.UI.Popup.CShiftOffsetDialog._validateApply |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>> |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lifetime` · L15–15

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource Drilling.UI.Popup.CShiftOffsetDialog._lifetime |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.CancellationTokenSource |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | new | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: _lifetime = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_range` · L16–16

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Popup.CShiftOffsetDialog._range |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_totalProvider` · L17–17

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool, double, double, (double X, double Y)> Drilling.UI.Popup.CShiftOffsetDialog._totalProvider |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<bool, double, double, (double X, double Y)> |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isLoading` · L18–18

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog._isLoading |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: _isLoading = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_ready` · L19–19

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog._ready |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L20–28

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:20–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L20-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, string?>, double?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shiftOffsetX | string | None | False /  |
| shiftOffsetY | string | None | False /  |
| headRowsProvider | System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>> | None | False /  |
| validateApply | System.Func<double, double, string?> | None | False /  |
| range | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | Task.FromResult | resolved | System.Threading.Tasks.Task<string?> System.Threading.Tasks.Task.FromResult<string?>(string?) |
| 26 | validateApply | resolved · 동적 구현 선택 가능 | string? System.Func<double, double, string?>.Invoke(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(validateApply(x, y)) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: validateApply(x, y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L30–37

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:30–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L30-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, string?>, double?, bool, System.Func<bool, double, double, (double X, double Y)>) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shiftOffsetX | string | None | False /  |
| shiftOffsetY | string | None | False /  |
| headRowsProvider | System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>> | None | False /  |
| validateApply | System.Func<double, double, string?> | None | False /  |
| range | double? | None | False /  |
| isRelative | bool | None | False /  |
| totalProvider | System.Func<bool, double, double, (double X, double Y)> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | Task.FromResult | resolved | System.Threading.Tasks.Task<string?> System.Threading.Tasks.Task.FromResult<string?>(string?) |
| 34 | validateApply | resolved · 동적 구현 선택 가능 | string? System.Func<double, double, string?>.Invoke(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(validateApply(x, y)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: validateApply(x, y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L39–48

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:39–48](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L39-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>>, double?, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>?) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shiftOffsetX | string | None | False /  |
| shiftOffsetY | string | None | False /  |
| headRowsProvider | System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>> | None | False /  |
| validateApply | System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>> | None | False /  |
| range | double? | None | False /  |
| loadOffsets | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L50–108

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:50–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L50-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CShiftOffsetDialog.CShiftOffsetDialog(string, string, System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>, System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>>, double?, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>?, bool, System.Func<bool, double, double, (double X, double Y)>?) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shiftOffsetX | string | None | False /  |
| shiftOffsetY | string | None | False /  |
| headRowsProvider | System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>> | None | False /  |
| validateApply | System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>> | None | False /  |
| range | double? | None | False /  |
| loadOffsets | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>? | None | False /  |
| isRelative | bool | None | False /  |
| totalProvider | System.Func<bool, double, double, (double X, double Y)>? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1935–1943](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1935-L1943) | new CShiftOffsetDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | InitializeComponent | unresolved | None |
| 65 | ShowRange | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.ShowRange(double?) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:121 |
| 70 | DataObject.AddPastingHandler | unresolved | None |
| 71 | DataObject.AddPastingHandler | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 56 | assignment | 값을 대상에 대입합니다: _totalProvider = totalProvider ?? ((_, x, y) => (x, y)) |
| 57 | assignment | 값을 대상에 대입합니다: _ready = loadOffsets is null |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 59 | assignment | 값을 대상에 대입합니다: RelModeRadio.IsEnabled = totalProvider is not null |
| 60 | assignment | 값을 대상에 대입합니다: RelModeRadio.IsChecked = isRelative && RelModeRadio.IsEnabled |
| 61 | assignment | 값을 대상에 대입합니다: AbsModeRadio.IsChecked = !isRelative &#124;&#124; !RelModeRadio.IsEnabled |
| 62 | assignment | 값을 대상에 대입합니다: _headRowsProvider = headRowsProvider |
| 63 | assignment | 값을 대상에 대입합니다: _validateApply = validateApply |
| 64 | assignment | 값을 대상에 대입합니다: _range = range |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowRange(range) |
| 66 | assignment | 값을 대상에 대입합니다: _isLoading = true |
| 67 | assignment | 값을 대상에 대입합니다: ShiftXTextBox.Text = shiftOffsetX |
| 68 | assignment | 값을 대상에 대입합니다: ShiftYTextBox.Text = shiftOffsetY |
| 69 | assignment | 값을 대상에 대입합니다: _isLoading = false |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DataObject.AddPastingHandler(ShiftXTextBox, NumericTextBoxPasting) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DataObject.AddPastingHandler(ShiftYTextBox, NumericTextBoxPasting) |
| 72 | if | 조건에 따라 분기합니다: if (loadOffsets is not null) |
| 74 | assignment | 값을 대상에 대입합니다: ApplyButton.IsEnabled = false |
| 75 | assignment | 값을 대상에 대입합니다: ApplyButton.Content = "불러오는 중…" |
| 77 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += OnLoaded |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L72 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `OnLoaded` · L78–107

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:78–107](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L78-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void OnLoaded(object, RoutedEventArgs) |
| 접근/수식자 | Private / async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| args | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 83 | RefreshPreview | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.RefreshPreview() · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:167 |
| 84 | ShiftXTextBox.Focus | unresolved | None |
| 85 | ShiftXTextBox.SelectAll | unresolved | None |
| 92 | loadOffsets | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 97 | RefreshPreview | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.RefreshPreview() · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:167 |
| 103 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 80 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded -= OnLoaded |
| 81 | if | 조건에 따라 분기합니다: if (_lifetime.IsCancellationRequested) |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshPreview() |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShiftXTextBox.Focus() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShiftXTextBox.SelectAll() |
| 86 | if | 조건에 따라 분기합니다: if (loadOffsets is null) |
| 87 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 89 | local-declaration | 지역 변수를 선언합니다: var token = _lifetime.Token; |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: token = _lifetime.Token |
| 90 | try | 예외 처리 범위입니다: try |
| 92 | await | 비동기 완료를 기다립니다: await loadOffsets(token) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: loadOffsets(token) |
| 93 | if | 조건에 따라 분기합니다: if (token.IsCancellationRequested) |
| 94 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 95 | assignment | 값을 대상에 대입합니다: ApplyButton.Content = "APPLY" |
| 96 | assignment | 값을 대상에 대입합니다: _ready = true |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshPreview() |
| 99 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 101 | if | 조건에 따라 분기합니다: if (token.IsCancellationRequested) |
| 102 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("Shift Offset 설정 실패", ex.Message, this) |
| 104 | if | 조건에 따라 분기합니다: if (!token.IsCancellationRequested) |
| 105 | assignment | 값을 대상에 대입합니다: DialogResult = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnLoaded"]
 N0["L81 if"]
 M -->|포함| N0
 N1["L86 if"]
 M -->|포함| N1
 N2["L90 try"]
 M -->|포함| N2
 N3["L93 if"]
 N2 -->|포함| N3
 N4["L99 catch"]
 N2 -->|포함| N4
 N5["L101 if"]
 N4 -->|포함| N5
 N6["L104 if"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnClosed` · L110–115

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:110–115](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L110-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.OnClosed(System.EventArgs) |
| 접근/수식자 | Protected / protected, override |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| e | System.EventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | _lifetime.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 113 | _lifetime.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 114 | base.OnClosed | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lifetime.Cancel() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lifetime.Dispose() |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: base.OnClosed(e) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultIsRelative` · L117–117

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog.ResultIsRelative |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultIsRelative` · L117–117

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog.ResultIsRelative.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ResultIsRelative` · L117–117

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.ResultIsRelative.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultShiftOffsetX` · L118–118

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetX |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultShiftOffsetX` · L118–118

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetX.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ResultShiftOffsetX` · L118–118

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetX.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ResultShiftOffsetY` · L119–119

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetY |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ResultShiftOffsetY` · L119–119

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetY.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ResultShiftOffsetY` · L119–119

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L119-L119)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.ResultShiftOffsetY.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowRange` · L121–153

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:121–153](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L121-L153)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.ShowRange(double?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| range | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L65-L65) | ShowRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 133 | line.Add | unresolved | None |
| 134 | line.Add | unresolved | None |
| 134 | Limit | resolved | Run Limit(string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:123 |
| 135 | line.Add | unresolved | None |
| 141 | line.Add | unresolved | None |
| 142 | line.Add | unresolved | None |
| 142 | Limit | resolved | Run Limit(string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:123 |
| 143 | line.Add | unresolved | None |
| 147 | range.Value.ToString | resolved | string double.ToString(System.IFormatProvider?) |
| 148 | line.Add | unresolved | None |
| 149 | line.Add | unresolved | None |
| 149 | Limit | resolved | Run Limit(string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:123 |
| 150 | line.Add | unresolved | None |
| 151 | line.Add | unresolved | None |
| 151 | Limit | resolved | Run Limit(string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:123 |
| 152 | line.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 130 | local-declaration | 지역 변수를 선언합니다: var line = RangeText.Inlines; |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: line = RangeText.Inlines |
| 131 | if | 조건에 따라 분기합니다: if (range is null) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add("Manual MOF 설계좌표 기준 · X, Y ") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(Limit("범위 제한 없음")) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Limit("범위 제한 없음") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(" · SHOT은 Glass 영역 안에 있어야 합니다.") |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 139 | if | 조건에 따라 분기합니다: if (range == 0) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add("Manual MOF 설계좌표 기준 · X와 Y 모두 ") |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(Limit("0")) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Limit("0") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(" mm만 입력할 수 있습니다.") |
| 144 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.Value.ToString(CultureInfo.InvariantCulture) |
| 147 | local-declaration | 지역 변수를 선언합니다: var value = range.Value.ToString(CultureInfo.InvariantCulture); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: value = range.Value.ToString(CultureInfo.InvariantCulture) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add("Manual MOF 설계좌표 기준 · X, Y 각각 ") |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(Limit("−" + value)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Limit("−" + value) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(" ~ ") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(Limit("+" + value)) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Limit("+" + value) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: line.Add(" mm까지 입력할 수 있습니다.") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowRange"]
 N0["L131 if"]
 M -->|포함| N0
 N1["L139 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Limit` · L123–128

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:123–128](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L123-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Run Limit(string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Run |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L134-L134) | Limit | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L142-L142) | Limit | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L149-L149) | Limit | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L151-L151) | Limit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 125 | new Run | unresolved | None |
| 126 | number.SetResourceReference | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 125 | assignment | 값을 대상에 대입합니다: FontWeight = FontWeights.Bold |
| 125 | assignment | 값을 대상에 대입합니다: FontSize = 16 |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Run(text) { FontWeight = FontWeights.Bold, FontSize = 16 } |
| 125 | local-declaration | 지역 변수를 선언합니다: var number = new Run(text) { FontWeight = FontWeights.Bold, FontSize = 16 }; |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: number = new Run(text) { FontWeight = FontWeights.Bold, FontSize = 16 } |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: number.SetResourceReference(TextElement.ForegroundProperty, "RangeLimitTextBrush") |
| 127 | return | 호출자에게 값 또는 제어를 반환합니다: return number; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnShiftInputChanged` · L155–163

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:155–163](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L155-L163)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.OnShiftInputChanged(object, TextChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | TextChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 162 | RefreshPreview | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.RefreshPreview() · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:167 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 157 | if | 조건에 따라 분기합니다: if (_isLoading) |
| 159 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshPreview() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnShiftInputChanged"]
 N0["L157 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnShiftModeChanged` · L165–165

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L165-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.OnShiftModeChanged(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 165 | RefreshPreview | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.RefreshPreview() · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:167 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshPreview() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshPreview` · L167–194

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:167–194](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L167-L194)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.RefreshPreview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L83-L83) | RefreshPreview | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L97-L97) | RefreshPreview | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L162-L162) | RefreshPreview | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L165-L165) | RefreshPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 177 | TryReadInputs | resolved | bool Drilling.UI.Popup.CShiftOffsetDialog.TryReadInputs(out double, out double, out string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:228 |
| 178 | TryResolveTotal | resolved | bool Drilling.UI.Popup.CShiftOffsetDialog.TryResolveTotal(bool, double, double, out double, out double, out string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:196 |
| 180 | ShowPreviewError | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.ShowPreviewError(string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:219 |
| 185 | _headRowsProvider | resolved · 동적 구현 선택 가능 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW> System.Func<double, double, System.Collections.Generic.IReadOnlyList<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>>.Invoke(double, double) |
| 186 | DrawPreview | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.DrawPreview(double, double, bool) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:266 |
| 187 | Format | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514 |
| 187 | Format | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514 |
| 192 | ShowPreviewError | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.ShowPreviewError(string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:219 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 169 | if | 조건에 따라 분기합니다: if (_isLoading &#124;&#124; ShiftXTextBox is null &#124;&#124; ShiftYTextBox is null &#124;&#124; AbsModeRadio is null &#124;&#124; RelModeRadio is null &#124;&#124; ApplyButton is null &#124;&#124; ModeDescriptionText is null &#124;&#124; StatusText is null &#124;&#124; HeadRowsControl is null &#124;&#124; Previ…) |
| 171 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 172 | local-declaration | 지역 변수를 선언합니다: var relative = RelModeRadio.IsChecked == true; |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: relative = RelModeRadio.IsChecked == true |
| 173 | assignment | 값을 대상에 대입합니다: ModeDescriptionText.Text = relative ? "REL 모드에서는 레시피의 마지막 가공 완료값에 입력값을 더합니다." + (_range is null ? "" : " 입력값과 누적값 모두 허용 범위 안에 있어야 합니다.") : "ABS 모드에서는 가공할 때마다 레시피 원점 기준으로 입력값을 적용합니다." |
| 173 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? "REL 모드에서는 레시피의 마지막 가공 완료값에 입력값을 더합니다." + (_range is null ? "" : " 입력값과 누적값 모두 허용 범위 안에 있어야 합니다.") : "ABS 모드에서는 가공할 때마다 레시피 원점 기준으로 입력값을 적용합니다." |
| 175 | conditional-expression | 조건에 따라 결과식을 선택합니다: _range is null ? "" : " 입력값과 누적값 모두 허용 범위 안에 있어야 합니다." |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadInputs(out var inputX, out var inputY, out var error) |
| 177 | if | 조건에 따라 분기합니다: if (!TryReadInputs(out var inputX, out var inputY, out var error) &#124;&#124; !TryResolveTotal(relative, inputX, inputY, out var totalX, out var totalY, out error)) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryResolveTotal(relative, inputX, inputY, out var totalX, out var totalY, out error) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowPreviewError(error) |
| 181 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 183 | try | 예외 처리 범위입니다: try |
| 185 | assignment | 값을 대상에 대입합니다: HeadRowsControl.ItemsSource = _headRowsProvider(totalX, totalY) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _headRowsProvider(totalX, totalY) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawPreview(totalX, totalY, isValid: true) |
| 187 | assignment | 값을 대상에 대입합니다: StatusText.Text = $"{(relative ? "REL" : "ABS")} 입력 X {Format(inputX)} / Y {Format(inputY)} mm" |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(inputX) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(inputY) |
| 187 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? "REL" : "ABS" |
| 188 | assignment | 값을 대상에 대입합니다: ApplyButton.IsEnabled = _ready |
| 190 | catch | 지정 예외를 처리합니다: catch (Exception errorValue) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShowPreviewError($"Shift 미리보기 실패 {errorValue.Message}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshPreview"]
 N0["L169 if"]
 M -->|포함| N0
 N1["L177 if"]
 M -->|포함| N1
 N2["L183 try"]
 M -->|포함| N2
 N3["L190 catch"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryResolveTotal` · L196–217

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:196–217](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L196-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog.TryResolveTotal(bool, double, double, out double, out double, out string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| relative | bool | None | False /  |
| inputX | double | None | False /  |
| inputY | double | None | False /  |
| totalX | double | Out | False /  |
| totalY | double | Out | False /  |
| error | string | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:178–178](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L178-L178) | TryResolveTotal | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:451–451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L451-L451) | TryResolveTotal | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 203 | _totalProvider | resolved · 동적 구현 선택 가능 | (double X, double Y) System.Func<bool, double, double, (double X, double Y)>.Invoke(bool, double, double) |
| 204 | CManualMofShiftOffset.RangeError | resolved | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) · Drilling.Common/Managers/CManualMofShiftOffset.cs:52 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 198 | assignment | 값을 대상에 대입합니다: totalX = totalY = 0.0 |
| 198 | assignment | 값을 대상에 대입합니다: totalY = 0.0 |
| 199 | assignment | 값을 대상에 대입합니다: error = "" |
| 200 | try | 예외 처리 범위입니다: try |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _totalProvider(relative, inputX, inputY) |
| 203 | local-declaration | 지역 변수를 선언합니다: var total = _totalProvider(relative, inputX, inputY); |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: total = _totalProvider(relative, inputX, inputY) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualMofShiftOffset.RangeError(total.X, total.Y, _range) |
| 204 | if | 조건에 따라 분기합니다: if (CManualMofShiftOffset.RangeError(total.X, total.Y, _range) is { } issue) |
| 206 | assignment | 값을 대상에 대입합니다: error = "다음 가공 적용값이 범위를 벗어났습니다.\n" + issue |
| 207 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 209 | assignment | 값을 대상에 대입합니다: totalX = total.X |
| 209 | assignment | 값을 대상에 대입합니다: totalY = total.Y |
| 210 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 212 | catch | 지정 예외를 처리합니다: catch (Exception errorValue) |
| 214 | assignment | 값을 대상에 대입합니다: error = $"적용값 계산 실패 {errorValue.Message}" |
| 215 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryResolveTotal"]
 N0["L200 try"]
 M -->|포함| N0
 N1["L204 if"]
 N0 -->|포함| N1
 N2["L212 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowPreviewError` · L219–226

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:219–226](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L219-L226)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.ShowPreviewError(string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| error | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:180–180](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L180-L180) | ShowPreviewError | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L192-L192) | ShowPreviewError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 223 | Array.Empty<ST_SHIFT_OFFSET_HEAD_ROW> | resolved | Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW[] System.Array.Empty<Drilling.UI.Popup.ST_SHIFT_OFFSET_HEAD_ROW>() |
| 224 | PreviewCanvas.Children.Clear | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 221 | assignment | 값을 대상에 대입합니다: StatusText.Text = error |
| 222 | assignment | 값을 대상에 대입합니다: ApplyButton.IsEnabled = false |
| 223 | assignment | 값을 대상에 대입합니다: HeadRowsControl.ItemsSource = Array.Empty<ST_SHIFT_OFFSET_HEAD_ROW>() |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<ST_SHIFT_OFFSET_HEAD_ROW>() |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewCanvas.Children.Clear() |
| 225 | assignment | 값을 대상에 대입합니다: PreviewCaptionText.Text = "다음 가공 적용값을 확인해 주세요." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryReadInputs` · L228–252

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:228–252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L228-L252)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog.TryReadInputs(out double, out double, out string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shiftX | double | Out | False /  |
| shiftY | double | Out | False /  |
| error | string | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:177–177](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L177-L177) | TryReadInputs | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:450–450](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L450-L450) | TryReadInputs | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 231 | TryParseFinite | candidate | OverloadResolutionFailure |
| 238 | TryParseFinite | candidate | OverloadResolutionFailure |
| 244 | GetRangeError | resolved | string? Drilling.UI.Popup.CShiftOffsetDialog.GetRangeError(double, double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:257 |
| 249 | RoundForApply | resolved | double Drilling.UI.Popup.CShiftOffsetDialog.RoundForApply(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:254 |
| 250 | RoundForApply | resolved | double Drilling.UI.Popup.CShiftOffsetDialog.RoundForApply(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:254 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 230 | assignment | 값을 대상에 대입합니다: error = "" |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseFinite(ShiftXTextBox.Text, out shiftX) |
| 231 | if | 조건에 따라 분기합니다: if (!TryParseFinite(ShiftXTextBox.Text, out shiftX)) |
| 233 | assignment | 값을 대상에 대입합니다: shiftY = 0.0 |
| 234 | assignment | 값을 대상에 대입합니다: error = "SHIFT OFFSET X 값을 확인하세요." |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseFinite(ShiftYTextBox.Text, out shiftY) |
| 238 | if | 조건에 따라 분기합니다: if (!TryParseFinite(ShiftYTextBox.Text, out shiftY)) |
| 240 | assignment | 값을 대상에 대입합니다: error = "SHIFT OFFSET Y 값을 확인하세요." |
| 241 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRangeError(shiftX, shiftY) |
| 244 | if | 조건에 따라 분기합니다: if (GetRangeError(shiftX, shiftY) is { } message) |
| 246 | assignment | 값을 대상에 대입합니다: error = message |
| 247 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 249 | assignment | 값을 대상에 대입합니다: shiftX = RoundForApply(shiftX) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundForApply(shiftX) |
| 250 | assignment | 값을 대상에 대입합니다: shiftY = RoundForApply(shiftY) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundForApply(shiftY) |
| 251 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryReadInputs"]
 N0["L231 if"]
 M -->|포함| N0
 N1["L238 if"]
 M -->|포함| N1
 N2["L244 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RoundForApply` · L254–254

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:254–254](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L254-L254)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Popup.CShiftOffsetDialog.RoundForApply(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L249-L249) | RoundForApply | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L250-L250) | RoundForApply | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L259-L259) | RoundForApply | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L259-L259) | RoundForApply | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 254 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 254 | Format | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(Format(value), CultureInfo.InvariantCulture) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetRangeError` · L257–259

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:257–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L257-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.UI.Popup.CShiftOffsetDialog.GetRangeError(double, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L244-L244) | GetRangeError | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L399-L399) | GetRangeError | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L399-L399) | GetRangeError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 258 | CManualMofShiftOffset.RangeError | resolved | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) · Drilling.Common/Managers/CManualMofShiftOffset.cs:52 |
| 259 | CManualMofShiftOffset.RangeError | resolved | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) · Drilling.Common/Managers/CManualMofShiftOffset.cs:52 |
| 259 | RoundForApply | resolved | double Drilling.UI.Popup.CShiftOffsetDialog.RoundForApply(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:254 |
| 259 | RoundForApply | resolved | double Drilling.UI.Popup.CShiftOffsetDialog.RoundForApply(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:254 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualMofShiftOffset.RangeError(x, y, _range) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualMofShiftOffset.RangeError(RoundForApply(x), RoundForApply(y), _range) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundForApply(x) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundForApply(y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseFinite` · L261–264

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:261–264](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L261-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog.TryParseFinite(string?, out double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string? | None | False /  |
| value | double | Out | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 263 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 263 | (text ?? "").Trim | resolved | string string.Trim() |
| 263 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse((text ?? "").Trim(), NumberStyles.Float, CultureInfo.InvariantCulture, out value) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (text ?? "").Trim() |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 263 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse((text ?? "").Trim(), NumberStyles.Float, CultureInfo.InvariantCulture, out value) && double.IsFinite(value); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawPreview` · L266–319

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:266–319](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L266-L319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.DrawPreview(double, double, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shiftX | double | None | False /  |
| shiftY | double | None | False /  |
| isValid | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L186-L186) | DrawPreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 268 | PreviewCanvas.Children.Clear | unresolved | None |
| 271 | FindResource | unresolved | None |
| 272 | FindResource | unresolved | None |
| 273 | FindResource | unresolved | None |
| 274 | FindResource | unresolved | None |
| 280 | Math.Abs | resolved | double System.Math.Abs(double) |
| 280 | Math.Abs | resolved | double System.Math.Abs(double) |
| 285 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 286 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 291 | AddPoint | candidate | OverloadResolutionFailure |
| 301 | AddArrow | candidate | OverloadResolutionFailure |
| 302 | AddPoint | candidate | OverloadResolutionFailure |
| 303 | AddText | candidate | OverloadResolutionFailure |
| 303 | Math.Clamp | candidate | OverloadResolutionFailure |
| 303 | Math.Clamp | candidate | OverloadResolutionFailure |
| 304 | AddText | candidate | OverloadResolutionFailure |
| 304 | Math.Clamp | candidate | OverloadResolutionFailure |
| 304 | Math.Clamp | candidate | OverloadResolutionFailure |
| 308 | AddPoint | candidate | OverloadResolutionFailure |
| 309 | AddText | candidate | OverloadResolutionFailure |
| 310 | AddText | candidate | OverloadResolutionFailure |
| 314 | AddLine | candidate | OverloadResolutionFailure |
| 315 | AddLine | candidate | OverloadResolutionFailure |
| 316 | AddText | candidate | OverloadResolutionFailure |
| 317 | AddText | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.AddText(string, double, double, Brush) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:357 |
| 318 | Format | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514 |
| 318 | Format | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewCanvas.Children.Clear() |
| 269 | conditional-expression | 조건에 따라 결과식을 선택합니다: PreviewCanvas.ActualWidth > 0 ? PreviewCanvas.ActualWidth : 360.0 |
| 269 | local-declaration | 지역 변수를 선언합니다: var width = PreviewCanvas.ActualWidth > 0 ? PreviewCanvas.ActualWidth : 360.0; |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: width = PreviewCanvas.ActualWidth > 0 ? PreviewCanvas.ActualWidth : 360.0 |
| 270 | conditional-expression | 조건에 따라 결과식을 선택합니다: PreviewCanvas.ActualHeight > 0 ? PreviewCanvas.ActualHeight : 220.0 |
| 270 | local-declaration | 지역 변수를 선언합니다: var height = PreviewCanvas.ActualHeight > 0 ? PreviewCanvas.ActualHeight : 220.0; |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: height = PreviewCanvas.ActualHeight > 0 ? PreviewCanvas.ActualHeight : 220.0 |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("PanelBorderBrush") |
| 271 | local-declaration | 지역 변수를 선언합니다: var gridBrush = (Brush)FindResource("PanelBorderBrush"); |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: gridBrush = (Brush)FindResource("PanelBorderBrush") |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("TextSecondaryBrush") |
| 272 | local-declaration | 지역 변수를 선언합니다: var beforeBrush = (Brush)FindResource("TextSecondaryBrush"); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: beforeBrush = (Brush)FindResource("TextSecondaryBrush") |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("StatusReadyBrush") |
| 273 | local-declaration | 지역 변수를 선언합니다: var afterBrush = (Brush)FindResource("StatusReadyBrush"); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: afterBrush = (Brush)FindResource("StatusReadyBrush") |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindResource("TextSecondaryBrush") |
| 274 | local-declaration | 지역 변수를 선언합니다: var textBrush = (Brush)FindResource("TextSecondaryBrush"); |
| 274 | variable-initializer | 변수의 초기값을 지정합니다: textBrush = (Brush)FindResource("TextSecondaryBrush") |
| 275 | local-declaration | 지역 변수를 선언합니다: var originX = width * 0.46; |
| 275 | variable-initializer | 변수의 초기값을 지정합니다: originX = width * 0.46 |
| 276 | local-declaration | 지역 변수를 선언합니다: var originY = height * 0.55; |
| 276 | variable-initializer | 변수의 초기값을 지정합니다: originY = height * 0.55 |
| 278 | if | 조건에 따라 분기합니다: if (isValid) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(shiftX) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(shiftY) |
| 280 | local-declaration | 지역 변수를 선언합니다: var hasShift = Math.Abs(shiftX) >= 0.000001 &#124;&#124; Math.Abs(shiftY) >= 0.000001; |
| 280 | variable-initializer | 변수의 초기값을 지정합니다: hasShift = Math.Abs(shiftX) >= 0.000001 &#124;&#124; Math.Abs(shiftY) >= 0.000001 |
| 281 | local-declaration | 지역 변수를 선언합니다: var dx = 0.0; |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: dx = 0.0 |
| 282 | local-declaration | 지역 변수를 선언합니다: var dy = 0.0; |
| 282 | variable-initializer | 변수의 초기값을 지정합니다: dy = 0.0 |
| 283 | if | 조건에 따라 분기합니다: if (hasShift) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt((shiftX * shiftX) + (shiftY * shiftY)) |
| 285 | local-declaration | 지역 변수를 선언합니다: var magnitude = Math.Sqrt((shiftX * shiftX) + (shiftY * shiftY)); |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: magnitude = Math.Sqrt((shiftX * shiftX) + (shiftY * shiftY)) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(magnitude * 45.0, 24.0, 82.0) |
| 286 | local-declaration | 지역 변수를 선언합니다: var displayLength = Math.Clamp(magnitude * 45.0, 24.0, 82.0); |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: displayLength = Math.Clamp(magnitude * 45.0, 24.0, 82.0) |
| 287 | assignment | 값을 대상에 대입합니다: dx = shiftX / magnitude * displayLength |
| 288 | assignment | 값을 대상에 대입합니다: dy = -shiftY / magnitude * displayLength |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddPoint(originX, originY, 11.0, beforeBrush, Brushes.Transparent, 2.0) |
| 292 | if | 조건에 따라 분기합니다: if (hasShift) |
| 294 | local-declaration | 지역 변수를 선언합니다: var afterX = originX + dx; |
| 294 | variable-initializer | 변수의 초기값을 지정합니다: afterX = originX + dx |
| 295 | local-declaration | 지역 변수를 선언합니다: var afterY = originY + dy; |
| 295 | variable-initializer | 변수의 초기값을 지정합니다: afterY = originY + dy |
| 296 | conditional-expression | 조건에 따라 결과식을 선택합니다: dx >= 0.0 ? originX - 66.0 : originX + 16.0 |
| 296 | local-declaration | 지역 변수를 선언합니다: var beforeLabelX = dx >= 0.0 ? originX - 66.0 : originX + 16.0; |
| 296 | variable-initializer | 변수의 초기값을 지정합니다: beforeLabelX = dx >= 0.0 ? originX - 66.0 : originX + 16.0 |
| 297 | conditional-expression | 조건에 따라 결과식을 선택합니다: dx >= 0.0 ? afterX + 14.0 : afterX - 62.0 |
| 297 | local-declaration | 지역 변수를 선언합니다: var afterLabelX = dx >= 0.0 ? afterX + 14.0 : afterX - 62.0; |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: afterLabelX = dx >= 0.0 ? afterX + 14.0 : afterX - 62.0 |
| 298 | conditional-expression | 조건에 따라 결과식을 선택합니다: dy >= 0.0 ? originY - 28.0 : originY + 12.0 |
| 298 | local-declaration | 지역 변수를 선언합니다: var beforeLabelY = dy >= 0.0 ? originY - 28.0 : originY + 12.0; |
| 298 | variable-initializer | 변수의 초기값을 지정합니다: beforeLabelY = dy >= 0.0 ? originY - 28.0 : originY + 12.0 |
| 299 | conditional-expression | 조건에 따라 결과식을 선택합니다: dy >= 0.0 ? afterY + 12.0 : afterY - 28.0 |
| 299 | local-declaration | 지역 변수를 선언합니다: var afterLabelY = dy >= 0.0 ? afterY + 12.0 : afterY - 28.0; |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: afterLabelY = dy >= 0.0 ? afterY + 12.0 : afterY - 28.0 |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddArrow(originX, originY, afterX, afterY, afterBrush) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddPoint(afterX, afterY, 12.0, afterBrush, afterBrush, 2.0) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddText("BEFORE", Math.Clamp(beforeLabelX, 8.0, width - 64.0), Math.Clamp(beforeLabelY, 8.0, height - 32.0), beforeBrush) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(beforeLabelX, 8.0, width - 64.0) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(beforeLabelY, 8.0, height - 32.0) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddText("AFTER", Math.Clamp(afterLabelX, 8.0, width - 58.0), Math.Clamp(afterLabelY, 8.0, height - 32.0), afterBrush) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(afterLabelX, 8.0, width - 58.0) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(afterLabelY, 8.0, height - 32.0) |
| 306 | else | 앞 조건이 거짓인 경로입니다: else |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddPoint(originX, originY, 6.0, afterBrush, afterBrush, 1.0) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddText("BEFORE", originX - 66.0, originY + 10.0, beforeBrush) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddText("AFTER", originX + 14.0, originY - 26.0, afterBrush) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLine(24, height - 26, width - 24, height - 26, gridBrush) |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLine(24, height - 26, 24, 24, gridBrush) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddText("Design X", width - 78, height - 22, textBrush) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddText("Design Y", 8, 28, textBrush) |
| 318 | assignment | 값을 대상에 대입합니다: PreviewCaptionText.Text = isValid ? $"다음 가공 적용값 X {Format(shiftX)} mm / Y {Format(shiftY)} mm" : "입력값을 확인하세요." |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(shiftX) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(shiftY) |
| 318 | conditional-expression | 조건에 따라 결과식을 선택합니다: isValid ? $"다음 가공 적용값 X {Format(shiftX)} mm / Y {Format(shiftY)} mm" : "입력값을 확인하세요." |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawPreview"]
 N0["L278 if"]
 M -->|포함| N0
 N1["L283 if"]
 N0 -->|포함| N1
 N2["L292 if"]
 N0 -->|포함| N2
 N3["L306 else"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddPoint` · L321–334

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:321–334](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L321-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.AddPoint(double, double, double, Brush, Brush, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| centerX | double | None | False /  |
| centerY | double | None | False /  |
| diameter | double | None | False /  |
| fill | Brush | None | False /  |
| stroke | Brush | None | False /  |
| strokeThickness | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 323 | new Ellipse | unresolved | None |
| 331 | Canvas.SetLeft | unresolved | None |
| 332 | Canvas.SetTop | unresolved | None |
| 333 | PreviewCanvas.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Ellipse { Width = diameter, Height = diameter, Fill = fill, Stroke = stroke, StrokeThickness = strokeThickness } |
| 323 | local-declaration | 지역 변수를 선언합니다: var point = new Ellipse { Width = diameter, Height = diameter, Fill = fill, Stroke = stroke, StrokeThickness = strokeThickness }; |
| 323 | variable-initializer | 변수의 초기값을 지정합니다: point = new Ellipse { Width = diameter, Height = diameter, Fill = fill, Stroke = stroke, StrokeThickness = strokeThickness } |
| 325 | assignment | 값을 대상에 대입합니다: Width = diameter |
| 326 | assignment | 값을 대상에 대입합니다: Height = diameter |
| 327 | assignment | 값을 대상에 대입합니다: Fill = fill |
| 328 | assignment | 값을 대상에 대입합니다: Stroke = stroke |
| 329 | assignment | 값을 대상에 대입합니다: StrokeThickness = strokeThickness |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Canvas.SetLeft(point, centerX - (diameter / 2.0)) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Canvas.SetTop(point, centerY - (diameter / 2.0)) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewCanvas.Children.Add(point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddLine` · L336–339

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:336–339](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L336-L339)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.AddLine(double, double, double, double, Brush, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x1 | double | None | False /  |
| y1 | double | None | False /  |
| x2 | double | None | False /  |
| y2 | double | None | False /  |
| stroke | Brush | None | False /  |
| thickness | double | None | True / 1 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:349–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L349-L349) | AddLine | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:353–353](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L353-L353) | AddLine | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:354–354](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L354-L354) | AddLine | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 338 | PreviewCanvas.Children.Add | unresolved | None |
| 338 | new Line | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 338 | assignment | 값을 대상에 대입합니다: X1 = x1 |
| 338 | assignment | 값을 대상에 대입합니다: Y1 = y1 |
| 338 | assignment | 값을 대상에 대입합니다: X2 = x2 |
| 338 | assignment | 값을 대상에 대입합니다: Y2 = y2 |
| 338 | assignment | 값을 대상에 대입합니다: Stroke = stroke |
| 338 | assignment | 값을 대상에 대입합니다: StrokeThickness = thickness |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewCanvas.Children.Add(new Line { X1 = x1, Y1 = y1, X2 = x2, Y2 = y2, Stroke = stroke, StrokeThickness = thickness }) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Line { X1 = x1, Y1 = y1, X2 = x2, Y2 = y2, Stroke = stroke, StrokeThickness = thickness } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddArrow` · L341–355

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:341–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L341-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.AddArrow(double, double, double, double, Brush) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x1 | double | None | False /  |
| y1 | double | None | False /  |
| x2 | double | None | False /  |
| y2 | double | None | False /  |
| stroke | Brush | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 343 | Math.Atan2 | resolved | double System.Math.Atan2(double, double) |
| 345 | Math.Cos | resolved | double System.Math.Cos(double) |
| 346 | Math.Sin | resolved | double System.Math.Sin(double) |
| 347 | Math.Cos | resolved | double System.Math.Cos(double) |
| 348 | Math.Sin | resolved | double System.Math.Sin(double) |
| 349 | AddLine | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.AddLine(double, double, double, double, Brush, double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:336 |
| 353 | AddLine | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.AddLine(double, double, double, double, Brush, double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:336 |
| 353 | Math.Cos | resolved | double System.Math.Cos(double) |
| 353 | Math.Sin | resolved | double System.Math.Sin(double) |
| 354 | AddLine | resolved | void Drilling.UI.Popup.CShiftOffsetDialog.AddLine(double, double, double, double, Brush, double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:336 |
| 354 | Math.Cos | resolved | double System.Math.Cos(double) |
| 354 | Math.Sin | resolved | double System.Math.Sin(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Atan2(y2 - y1, x2 - x1) |
| 343 | local-declaration | 지역 변수를 선언합니다: var angle = Math.Atan2(y2 - y1, x2 - x1); |
| 343 | variable-initializer | 변수의 초기값을 지정합니다: angle = Math.Atan2(y2 - y1, x2 - x1) |
| 344 | local-declaration | 지역 변수를 선언합니다: const double pointRadius = 7.0; |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: pointRadius = 7.0 |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(angle) |
| 345 | local-declaration | 지역 변수를 선언합니다: var startX = x1 + Math.Cos(angle) * pointRadius; |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: startX = x1 + Math.Cos(angle) * pointRadius |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(angle) |
| 346 | local-declaration | 지역 변수를 선언합니다: var startY = y1 + Math.Sin(angle) * pointRadius; |
| 346 | variable-initializer | 변수의 초기값을 지정합니다: startY = y1 + Math.Sin(angle) * pointRadius |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(angle) |
| 347 | local-declaration | 지역 변수를 선언합니다: var endX = x2 - Math.Cos(angle) * pointRadius; |
| 347 | variable-initializer | 변수의 초기값을 지정합니다: endX = x2 - Math.Cos(angle) * pointRadius |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(angle) |
| 348 | local-declaration | 지역 변수를 선언합니다: var endY = y2 - Math.Sin(angle) * pointRadius; |
| 348 | variable-initializer | 변수의 초기값을 지정합니다: endY = y2 - Math.Sin(angle) * pointRadius |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLine(startX, startY, endX, endY, stroke, 2.0) |
| 350 | local-declaration | 지역 변수를 선언합니다: const double length = 9.0; |
| 350 | variable-initializer | 변수의 초기값을 지정합니다: length = 9.0 |
| 351 | local-declaration | 지역 변수를 선언합니다: var left = angle + Math.PI * 0.82; |
| 351 | variable-initializer | 변수의 초기값을 지정합니다: left = angle + Math.PI * 0.82 |
| 352 | local-declaration | 지역 변수를 선언합니다: var right = angle - Math.PI * 0.82; |
| 352 | variable-initializer | 변수의 초기값을 지정합니다: right = angle - Math.PI * 0.82 |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLine(endX, endY, endX + Math.Cos(left) * length, endY + Math.Sin(left) * length, stroke, 2.0) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(left) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(left) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddLine(endX, endY, endX + Math.Cos(right) * length, endY + Math.Sin(right) * length, stroke, 2.0) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(right) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(right) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddText` · L357–369

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:357–369](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L357-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.AddText(string, double, double, Brush) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |
| foreground | Brush | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L317-L317) | AddText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 359 | new TextBlock | unresolved | None |
| 366 | Canvas.SetLeft | unresolved | None |
| 367 | Canvas.SetTop | unresolved | None |
| 368 | PreviewCanvas.Children.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TextBlock { Text = text, Foreground = foreground, FontSize = 12.0, FontWeight = FontWeights.SemiBold } |
| 359 | local-declaration | 지역 변수를 선언합니다: var label = new TextBlock { Text = text, Foreground = foreground, FontSize = 12.0, FontWeight = FontWeights.SemiBold }; |
| 359 | variable-initializer | 변수의 초기값을 지정합니다: label = new TextBlock { Text = text, Foreground = foreground, FontSize = 12.0, FontWeight = FontWeights.SemiBold } |
| 361 | assignment | 값을 대상에 대입합니다: Text = text |
| 362 | assignment | 값을 대상에 대입합니다: Foreground = foreground |
| 363 | assignment | 값을 대상에 대입합니다: FontSize = 12.0 |
| 364 | assignment | 값을 대상에 대입합니다: FontWeight = FontWeights.SemiBold |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Canvas.SetLeft(label, x) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Canvas.SetTop(label, y) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PreviewCanvas.Children.Add(label) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NumericTextBoxPreviewTextInput` · L371–379

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:371–379](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L371-L379)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.NumericTextBoxPreviewTextInput(object, TextCompositionEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | TextCompositionEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 378 | CanEnterValue | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 373 | if | 조건에 따라 분기합니다: if (sender is not TextBox textBox) |
| 375 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 378 | assignment | 값을 대상에 대입합니다: e.Handled = !CanEnterValue(textBox, e.Text) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanEnterValue(textBox, e.Text) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NumericTextBoxPreviewTextInput"]
 N0["L373 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NumericTextBoxPasting` · L381–387

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:381–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L381-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.NumericTextBoxPasting(object, DataObjectPastingEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | DataObjectPastingEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 383 | e.DataObject.GetDataPresent | unresolved | None |
| 383 | e.DataObject.GetData | unresolved | None |
| 383 | CanEnterValue | resolved | bool Drilling.UI.Popup.CShiftOffsetDialog.CanEnterValue(TextBox, string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:389 |
| 385 | e.CancelCommand | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.DataObject.GetDataPresent(DataFormats.UnicodeText) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.DataObject.GetData(DataFormats.UnicodeText) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanEnterValue(textBox, pastedText) |
| 383 | if | 조건에 따라 분기합니다: if (sender is not TextBox textBox &#124;&#124; !e.DataObject.GetDataPresent(DataFormats.UnicodeText) &#124;&#124; e.DataObject.GetData(DataFormats.UnicodeText) is not string pastedText &#124;&#124; !CanEnterValue(textBox, pastedText)) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.CancelCommand() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NumericTextBoxPasting"]
 N0["L383 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CanEnterValue` · L389–407

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:389–407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L389-L407)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog.CanEnterValue(TextBox, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| field | TextBox | None | False /  |
| input | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:383–383](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L383-L383) | CanEnterValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 391 | CreateProspectiveValue | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.CreateProspectiveValue(TextBox, string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:409 |
| 392 | IsValidNumericInput | resolved | bool Drilling.UI.Popup.CShiftOffsetDialog.IsValidNumericInput(string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:417 |
| 396 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 399 | GetRangeError | resolved | string? Drilling.UI.Popup.CShiftOffsetDialog.GetRangeError(double, double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:257 |
| 399 | GetRangeError | resolved | string? Drilling.UI.Popup.CShiftOffsetDialog.GetRangeError(double, double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:257 |
| 403 | CRecipeConfirmDialog.ShowWarning | candidate | OverloadResolutionFailure |
| 404 | field.Focus | unresolved | None |
| 405 | field.SelectAll | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateProspectiveValue(field, input) |
| 391 | local-declaration | 지역 변수를 선언합니다: var text = CreateProspectiveValue(field, input); |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: text = CreateProspectiveValue(field, input) |
| 392 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsValidNumericInput(text) |
| 392 | if | 조건에 따라 분기합니다: if (!IsValidNumericInput(text)) |
| 393 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 394 | if | 조건에 따라 분기합니다: if (text is "" or "-" or "." or "-.") |
| 395 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 396 | if | 조건에 따라 분기합니다: if (!double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value)) |
| 397 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRangeError(value, 0) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetRangeError(0, value) |
| 399 | conditional-expression | 조건에 따라 결과식을 선택합니다: field == ShiftXTextBox ? GetRangeError(value, 0) : GetRangeError(0, value) |
| 399 | local-declaration | 지역 변수를 선언합니다: var error = field == ShiftXTextBox ? GetRangeError(value, 0) : GetRangeError(0, value); |
| 399 | variable-initializer | 변수의 초기값을 지정합니다: error = field == ShiftXTextBox ? GetRangeError(value, 0) : GetRangeError(0, value) |
| 400 | if | 조건에 따라 분기합니다: if (error is null) |
| 401 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowWarning("Shift Offset 범위 초과", error, this) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.Focus() |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: field.SelectAll() |
| 406 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CanEnterValue"]
 N0["L392 if"]
 M -->|포함| N0
 N1["L394 if"]
 M -->|포함| N1
 N2["L396 if"]
 M -->|포함| N2
 N3["L400 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateProspectiveValue` · L409–415

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:409–415](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L409-L415)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CShiftOffsetDialog.CreateProspectiveValue(TextBox, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| textBox | TextBox | None | False /  |
| input | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:391–391](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L391-L391) | CreateProspectiveValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 412 | Math.Clamp | candidate | OverloadResolutionFailure |
| 413 | Math.Clamp | candidate | OverloadResolutionFailure |
| 414 | text.Remove(start, length).Insert | unresolved | None |
| 414 | text.Remove | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 411 | local-declaration | 지역 변수를 선언합니다: var text = textBox.Text ?? ""; |
| 411 | variable-initializer | 변수의 초기값을 지정합니다: text = textBox.Text ?? "" |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(textBox.SelectionStart, 0, text.Length) |
| 412 | local-declaration | 지역 변수를 선언합니다: var start = Math.Clamp(textBox.SelectionStart, 0, text.Length); |
| 412 | variable-initializer | 변수의 초기값을 지정합니다: start = Math.Clamp(textBox.SelectionStart, 0, text.Length) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(textBox.SelectionLength, 0, text.Length - start) |
| 413 | local-declaration | 지역 변수를 선언합니다: var length = Math.Clamp(textBox.SelectionLength, 0, text.Length - start); |
| 413 | variable-initializer | 변수의 초기값을 지정합니다: length = Math.Clamp(textBox.SelectionLength, 0, text.Length - start) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Remove(start, length).Insert(start, input) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Remove(start, length) |
| 414 | return | 호출자에게 값 또는 제어를 반환합니다: return text.Remove(start, length).Insert(start, input); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsValidNumericInput` · L417–442

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:417–442](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L417-L442)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CShiftOffsetDialog.IsValidNumericInput(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L392-L392) | IsValidNumericInput | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 428 | char.IsDigit | resolved | bool char.IsDigit(char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 419 | if | 조건에 따라 분기합니다: if (value.Length == 0 &#124;&#124; value == "-") |
| 421 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 424 | conditional-expression | 조건에 따라 결과식을 선택합니다: value[0] == '-' ? value[1..] : value |
| 424 | local-declaration | 지역 변수를 선언합니다: var unsigned = value[0] == '-' ? value[1..] : value; |
| 424 | variable-initializer | 변수의 초기값을 지정합니다: unsigned = value[0] == '-' ? value[1..] : value |
| 425 | local-declaration | 지역 변수를 선언합니다: var decimalPointCount = 0; |
| 425 | variable-initializer | 변수의 초기값을 지정합니다: decimalPointCount = 0 |
| 426 | foreach | 컬렉션 요소를 순회합니다: foreach (var character in unsigned) |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: char.IsDigit(character) |
| 428 | if | 조건에 따라 분기합니다: if (char.IsDigit(character)) |
| 430 | continue | 다음 반복으로 진행합니다: continue; |
| 433 | if | 조건에 따라 분기합니다: if (character == '.' && ++decimalPointCount == 1) |
| 435 | continue | 다음 반복으로 진행합니다: continue; |
| 438 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 441 | return | 호출자에게 값 또는 제어를 반환합니다: return unsigned.Length > 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IsValidNumericInput"]
 N0["L419 if"]
 M -->|포함| N0
 N1["L426 foreach"]
 M -->|포함| N1
 N2["L428 if"]
 N1 -->|포함| N2
 N3["L433 if"]
 N1 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnApplyClicked` · L444–498

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:444–498](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L444-L498)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.OnApplyClicked(object, RoutedEventArgs) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 450 | TryReadInputs | resolved | bool Drilling.UI.Popup.CShiftOffsetDialog.TryReadInputs(out double, out double, out string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:228 |
| 451 | TryResolveTotal | resolved | bool Drilling.UI.Popup.CShiftOffsetDialog.TryResolveTotal(bool, double, double, out double, out double, out string) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:196 |
| 453 | MessageBox.Show | unresolved | None |
| 466 | _validateApply | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string?> System.Func<double, double, System.Threading.CancellationToken, System.Threading.Tasks.Task<string?>>.Invoke(double, double, System.Threading.CancellationToken) |
| 472 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 488 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 490 | MessageBox.Show | unresolved | None |
| 495 | Format | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514 |
| 496 | Format | resolved | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) · Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 446 | if | 조건에 따라 분기합니다: if (!ApplyButton.IsEnabled &#124;&#124; _lifetime.IsCancellationRequested) |
| 447 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 449 | local-declaration | 지역 변수를 선언합니다: var relative = RelModeRadio.IsChecked == true; |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: relative = RelModeRadio.IsChecked == true |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryReadInputs(out var shiftX, out var shiftY, out var error) |
| 450 | if | 조건에 따라 분기합니다: if (!TryReadInputs(out var shiftX, out var shiftY, out var error) &#124;&#124; !TryResolveTotal(relative, shiftX, shiftY, out var totalX, out var totalY, out error)) |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryResolveTotal(relative, shiftX, shiftY, out var totalX, out var totalY, out error) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(this, error, "입력값 오류", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 454 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 457 | local-declaration | 지역 변수를 선언합니다: var token = _lifetime.Token; |
| 457 | variable-initializer | 변수의 초기값을 지정합니다: token = _lifetime.Token |
| 458 | assignment | 값을 대상에 대입합니다: _ready = false |
| 459 | local-declaration | 지역 변수를 선언합니다: var allowRelative = RelModeRadio.IsEnabled; |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: allowRelative = RelModeRadio.IsEnabled |
| 460 | assignment | 값을 대상에 대입합니다: AbsModeRadio.IsEnabled = RelModeRadio.IsEnabled = false |
| 460 | assignment | 값을 대상에 대입합니다: RelModeRadio.IsEnabled = false |
| 461 | assignment | 값을 대상에 대입합니다: ApplyButton.IsEnabled = ShiftXTextBox.IsEnabled = ShiftYTextBox.IsEnabled = false |
| 461 | assignment | 값을 대상에 대입합니다: ShiftXTextBox.IsEnabled = ShiftYTextBox.IsEnabled = false |
| 461 | assignment | 값을 대상에 대입합니다: ShiftYTextBox.IsEnabled = false |
| 462 | assignment | 값을 대상에 대입합니다: ApplyButton.Content = "검증 중…" |
| 463 | local-declaration | 지역 변수를 선언합니다: string? validationMessage; |
| 464 | try | 예외 처리 범위입니다: try |
| 466 | assignment | 값을 대상에 대입합니다: validationMessage = await _validateApply(totalX, totalY, token) |
| 466 | await | 비동기 완료를 기다립니다: await _validateApply(totalX, totalY, token) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _validateApply(totalX, totalY, token) |
| 468 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 470 | if | 조건에 따라 분기합니다: if (token.IsCancellationRequested) |
| 471 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 472 | assignment | 값을 대상에 대입합니다: validationMessage = string.IsNullOrWhiteSpace(ex.Message) ? "Shift Offset 설정 실패" : ex.Message |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(ex.Message) |
| 472 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(ex.Message) ? "Shift Offset 설정 실패" : ex.Message |
| 474 | finally | 종료 정리 구간입니다: finally |
| 476 | if | 조건에 따라 분기합니다: if (!token.IsCancellationRequested) |
| 478 | assignment | 값을 대상에 대입합니다: ApplyButton.Content = "APPLY" |
| 479 | assignment | 값을 대상에 대입합니다: _ready = true |
| 480 | assignment | 값을 대상에 대입합니다: RelModeRadio.IsEnabled = allowRelative |
| 481 | assignment | 값을 대상에 대입합니다: AbsModeRadio.IsEnabled = true |
| 482 | assignment | 값을 대상에 대입합니다: ApplyButton.IsEnabled = ShiftXTextBox.IsEnabled = ShiftYTextBox.IsEnabled = true |
| 482 | assignment | 값을 대상에 대입합니다: ShiftXTextBox.IsEnabled = ShiftYTextBox.IsEnabled = true |
| 482 | assignment | 값을 대상에 대입합니다: ShiftYTextBox.IsEnabled = true |
| 486 | if | 조건에 따라 분기합니다: if (token.IsCancellationRequested) |
| 487 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(validationMessage) |
| 488 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(validationMessage)) |
| 490 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MessageBox.Show(this, validationMessage, "Shift Offset 적용 불가", MessageBoxButton.OK, MessageBoxImage.Warning) |
| 491 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 494 | assignment | 값을 대상에 대입합니다: ResultIsRelative = relative |
| 495 | assignment | 값을 대상에 대입합니다: ResultShiftOffsetX = Format(shiftX) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(shiftX) |
| 496 | assignment | 값을 대상에 대입합니다: ResultShiftOffsetY = Format(shiftY) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Format(shiftY) |
| 497 | assignment | 값을 대상에 대입합니다: DialogResult = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnApplyClicked"]
 N0["L446 if"]
 M -->|포함| N0
 N1["L450 if"]
 M -->|포함| N1
 N2["L464 try"]
 M -->|포함| N2
 N3["L468 catch"]
 N2 -->|포함| N3
 N4["L470 if"]
 N3 -->|포함| N4
 N5["L474 finally"]
 N2 -->|포함| N5
 N6["L476 if"]
 N5 -->|포함| N6
 N7["L486 if"]
 M -->|포함| N7
 N8["L488 if"]
 M -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnCloseClicked` · L500–503

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:500–503](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L500-L503)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.OnCloseClicked(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 502 | assignment | 값을 대상에 대입합니다: DialogResult = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WindowKeyDown` · L505–512

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:505–512](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L505-L512)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CShiftOffsetDialog.WindowKeyDown(object, KeyEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | KeyEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 507 | if | 조건에 따라 분기합니다: if (e.Key == Key.Escape) |
| 509 | assignment | 값을 대상에 대입합니다: e.Handled = true |
| 510 | assignment | 값을 대상에 대입합니다: DialogResult = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WindowKeyDown"]
 N0["L507 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Format` · L514–517

[Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:514–517](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L514-L517)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CShiftOffsetDialog.Format(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:270:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L187-L187) | Format | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:187–187](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L187-L187) | Format | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:254–254](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L254-L254) | Format | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L318-L318) | Format | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L318-L318) | Format | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L495-L495) | Format | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L496-L496) | Format | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 516 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 516 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.###", CultureInfo.InvariantCulture) |
| 516 | return | 호출자에게 값 또는 제어를 반환합니다: return value.ToString("0.###", CultureInfo.InvariantCulture); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
