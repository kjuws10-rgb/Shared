# Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | ed1ba1e8812b06c276063acca63e682c3d640372767c03a8ba2474ebf7866164 |
| 파일 분류 | code |
| 원본 크기/행 | 3,412 bytes / 76 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/e57ca9369cdb3b62436d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| EN_REVIEW_SHIFT_OFFSET_CHOICE | EnumDeclaration | 7–12 | EN_REVIEW_SHIFT_OFFSET_CHOICE |
| CReviewShiftOffsetDialog | ClassDeclaration | 14–76 | CReviewShiftOffsetDialog: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Cancel | EnumMemberDeclaration | L9–9 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE.Cancel |
| Apply | EnumMemberDeclaration | L10–10 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE.Apply |
| WithoutShift | EnumMemberDeclaration | L11–11 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE.WithoutShift |
| _choice | FieldDeclaration | L16–16 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE Drilling.UI.Popup.CReviewShiftOffsetDialog._choice |
| _canApplyHistory | FieldDeclaration | L17–17 | bool Drilling.UI.Popup.CReviewShiftOffsetDialog._canApplyHistory |
| .ctor | ConstructorDeclaration | L19–45 | Drilling.UI.Popup.CReviewShiftOffsetDialog.CReviewShiftOffsetDialog(Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION, string, string?) |
| Show | MethodDeclaration | L47–55 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE Drilling.UI.Popup.CReviewShiftOffsetDialog.Show(Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION, string, string?) |
| OnApplyClicked | MethodDeclaration | L57–63 | void Drilling.UI.Popup.CReviewShiftOffsetDialog.OnApplyClicked(object, RoutedEventArgs) |
| OnWithoutShiftClicked | MethodDeclaration | L65–69 | void Drilling.UI.Popup.CReviewShiftOffsetDialog.OnWithoutShiftClicked(object, RoutedEventArgs) |
| OnCancelClicked | MethodDeclaration | L71–75 | void Drilling.UI.Popup.CReviewShiftOffsetDialog.OnCancelClicked(object, RoutedEventArgs) |

## 멤버별 상세 계약·호출·처리 해설

### EnumMemberDeclaration `Cancel` · L9–9

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE.Cancel |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:118:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Apply` · L10–10

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE.Apply |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:118:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `WithoutShift` · L11–11

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE.WithoutShift |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:118:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_choice` · L16–16

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE Drilling.UI.Popup.CReviewShiftOffsetDialog._choice |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:212:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: _choice = EN_REVIEW_SHIFT_OFFSET_CHOICE.Cancel |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_canApplyHistory` · L17–17

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CReviewShiftOffsetDialog._canApplyHistory |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:212:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L19–45

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:19–45](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L19-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CReviewShiftOffsetDialog.CReviewShiftOffsetDialog(Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION, string, string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:212:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| completion | Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION | None | False /  |
| context | string | None | False /  |
| recipeId | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:49–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L49-L52) | new CReviewShiftOffsetDialog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | InitializeComponent | unresolved | None |
| 22 | .Trim | resolved | string string.Trim() |
| 23 | .Trim | resolved | string string.Trim() |
| 26 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 42 | completion.CompletedAt.ToLocalTime().ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 42 | completion.CompletedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 22 | local-declaration | 지역 변수를 선언합니다: var sourceRecipe = completion.RecipeId?.Trim() ?? ""; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: sourceRecipe = completion.RecipeId?.Trim() ?? "" |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 23 | local-declaration | 지역 변수를 선언합니다: var selectedRecipe = recipeId?.Trim() ?? ""; |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: selectedRecipe = recipeId?.Trim() ?? "" |
| 24 | local-declaration | 지역 변수를 선언합니다: var sourceKnown = sourceRecipe.Length > 0; |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: sourceKnown = sourceRecipe.Length > 0 |
| 25 | local-declaration | 지역 변수를 선언합니다: var selectedKnown = selectedRecipe.Length > 0; |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: selectedKnown = selectedRecipe.Length > 0 |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(sourceRecipe, selectedRecipe, StringComparison.OrdinalIgnoreCase) |
| 26 | local-declaration | 지역 변수를 선언합니다: var mismatch = sourceKnown && selectedKnown && !string.Equals(sourceRecipe, selectedRecipe, StringComparison.OrdinalIgnoreCase); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: mismatch = sourceKnown && selectedKnown && !string.Equals(sourceRecipe, selectedRecipe, StringComparison.OrdinalIgnoreCase) |
| 27 | assignment | 값을 대상에 대입합니다: _canApplyHistory = !mismatch |
| 28 | assignment | 값을 대상에 대입합니다: ApplyShiftButton.IsEnabled = _canApplyHistory |
| 29 | conditional-expression | 조건에 따라 결과식을 선택합니다: sourceKnown ? sourceRecipe : "기록 없음" |
| 29 | local-declaration | 지역 변수를 선언합니다: var recipeContext = $"가공 Recipe {(sourceKnown ? sourceRecipe : "기록 없음")}\n" + $"검사 Recipe {(selectedKnown ? selectedRecipe : "미선택")}"; |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: recipeContext = $"가공 Recipe {(sourceKnown ? sourceRecipe : "기록 없음")}\n" + $"검사 Recipe {(selectedKnown ? selectedRecipe : "미선택")}" |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectedKnown ? selectedRecipe : "미선택" |
| 31 | conditional-expression | 조건에 따라 결과식을 선택합니다: !sourceKnown ? "이전 가공 이력에는 Recipe가 없어 일치 여부를 확인할 수 없습니다. 적용 전에 확인해 주세요." : mismatch ? "가공 Recipe와 검사 Recipe가 달라 해당 Shift를 적용할 수 없습니다." : !selectedKnown ? "검사 Recipe가 없어 일치 여부를 확인할 수 없습니다." : "가공 Recipe와 검사 Recipe가 일치합니다." |
| 31 | local-declaration | 지역 변수를 선언합니다: var historyNotice = !sourceKnown ? "이전 가공 이력에는 Recipe가 없어 일치 여부를 확인할 수 없습니다. 적용 전에 확인해 주세요." : mismatch ? "가공 Recipe와 검사 Recipe가 달라 해당 Shift를 적용할 수 없습니다." : !selectedKnown ? "검사 Recipe가 없어 일치 여부를 확인할 수 없습니다." : "가공 Recipe와 검사 Reci |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: historyNotice = !sourceKnown ? "이전 가공 이력에는 Recipe가 없어 일치 여부를 확인할 수 없습니다. 적용 전에 확인해 주세요." : mismatch ? "가공 Recipe와 검사 Recipe가 달라 해당 Shift를 적용할 수 없습니다." : !selectedKnown ? "검사 Recipe가 없어 일치 여부를 확인할 수 없습니다." : "가공 Recipe와 검사 Recipe가  |
| 33 | conditional-expression | 조건에 따라 결과식을 선택합니다: mismatch ? "가공 Recipe와 검사 Recipe가 달라 해당 Shift를 적용할 수 없습니다." : !selectedKnown ? "검사 Recipe가 없어 일치 여부를 확인할 수 없습니다." : "가공 Recipe와 검사 Recipe가 일치합니다." |
| 35 | conditional-expression | 조건에 따라 결과식을 선택합니다: !selectedKnown ? "검사 Recipe가 없어 일치 여부를 확인할 수 없습니다." : "가공 Recipe와 검사 Recipe가 일치합니다." |
| 38 | assignment | 값을 대상에 대입합니다: ContextText.Text = $"{context}\n\n{recipeContext}\n{historyNotice}" |
| 39 | assignment | 값을 대상에 대입합니다: ApplyShiftButton.ToolTip = mismatch ? "미적용 검사를 선택하거나 취소해 주세요." : "최근 완료한 수동 가공의 누적 Shift를 검사에 적용합니다." |
| 39 | conditional-expression | 조건에 따라 결과식을 선택합니다: mismatch ? "미적용 검사를 선택하거나 취소해 주세요." : "최근 완료한 수동 가공의 누적 Shift를 검사에 적용합니다." |
| 42 | assignment | 값을 대상에 대입합니다: CompletedAtText.Text = completion.CompletedAt.ToLocalTime().ToString("yyyy-MM-dd HH:mm:ss", CultureInfo.InvariantCulture) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completion.CompletedAt.ToLocalTime().ToString("yyyy-MM-dd HH:mm:ss", CultureInfo.InvariantCulture) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completion.CompletedAt.ToLocalTime() |
| 43 | assignment | 값을 대상에 대입합니다: ShiftXText.Text = $"{completion.ShiftOffsetX:+0.000000;-0.000000;0.000000} mm" |
| 44 | assignment | 값을 대상에 대입합니다: ShiftYText.Text = $"{completion.ShiftOffsetY:+0.000000;-0.000000;0.000000} mm" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Show` · L47–55

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:47–55](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L47-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE Drilling.UI.Popup.CReviewShiftOffsetDialog.Show(Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION, string, string?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:212:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| completion | Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION | None | False /  |
| context | string | None | False /  |
| recipeId | string? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:228–228](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L228-L228) | CReviewShiftOffsetDialog.Show | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L39-L39) | CReviewShiftOffsetDialog.Show | False |
| [Drilling.UI/Menu/Menus/CMenuReview.cs:2551–2551](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2551-L2551) | CReviewShiftOffsetDialog.Show | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 49 | new CReviewShiftOffsetDialog | resolved | Drilling.UI.Popup.CReviewShiftOffsetDialog.CReviewShiftOffsetDialog(Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION, string, string?) · Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:19 |
| 53 | dialog.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewShiftOffsetDialog(completion, context, recipeId) { Owner = Application.Current?.MainWindow } |
| 49 | local-declaration | 지역 변수를 선언합니다: var dialog = new CReviewShiftOffsetDialog(completion, context, recipeId) { Owner = Application.Current?.MainWindow }; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CReviewShiftOffsetDialog(completion, context, recipeId) { Owner = Application.Current?.MainWindow } |
| 51 | assignment | 값을 대상에 대입합니다: Owner = Application.Current?.MainWindow |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return dialog._choice; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnApplyClicked` · L57–63

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:57–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L57-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CReviewShiftOffsetDialog.OnApplyClicked(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:212:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | if | 조건에 따라 분기합니다: if (!_canApplyHistory) |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 61 | assignment | 값을 대상에 대입합니다: _choice = EN_REVIEW_SHIFT_OFFSET_CHOICE.Apply |
| 62 | assignment | 값을 대상에 대입합니다: DialogResult = true |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["OnApplyClicked"]
 N0["L60 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnWithoutShiftClicked` · L65–69

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:65–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L65-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CReviewShiftOffsetDialog.OnWithoutShiftClicked(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:212:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | assignment | 값을 대상에 대입합니다: _choice = EN_REVIEW_SHIFT_OFFSET_CHOICE.WithoutShift |
| 68 | assignment | 값을 대상에 대입합니다: DialogResult = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OnCancelClicked` · L71–75

[Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:71–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs#L71-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CReviewShiftOffsetDialog.OnCancelClicked(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:212:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 73 | assignment | 값을 대상에 대입합니다: _choice = EN_REVIEW_SHIFT_OFFSET_CHOICE.Cancel |
| 74 | assignment | 값을 대상에 대입합니다: DialogResult = false |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
