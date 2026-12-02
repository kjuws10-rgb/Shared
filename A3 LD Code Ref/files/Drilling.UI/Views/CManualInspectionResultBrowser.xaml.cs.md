# Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | b30fb3fa634ac0a2829492c175b8703d61245ba4147875cf3776471f6a3d10e7 |
| 파일 분류 | code |
| 원본 크기/행 | 8,251 bytes / 198 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/42d789655be14d05bd0c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionResultBrowserNode | ClassDeclaration | 8–18 | CManualInspectionResultBrowserNode |
| CManualInspectionResultBrowserChoice | RecordDeclaration | 20–20 | CManualInspectionResultBrowserChoice |
| CManualInspectionResultBrowser | ClassDeclaration | 23–198 | CManualInspectionResultBrowser: Window |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Name | PropertyDeclaration | L10–10 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Name |
| get_Name | GetAccessorDeclaration | L10–10 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Name.get |
| set_Name | InitAccessorDeclaration | L10–10 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Name.init |
| Detail | PropertyDeclaration | L11–11 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Detail |
| get_Detail | GetAccessorDeclaration | L11–11 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Detail.get |
| set_Detail | InitAccessorDeclaration | L11–11 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Detail.init |
| Path | PropertyDeclaration | L12–12 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Path |
| get_Path | GetAccessorDeclaration | L12–12 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Path.get |
| set_Path | InitAccessorDeclaration | L12–12 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Path.init |
| ToolTip | PropertyDeclaration | L13–13 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.ToolTip |
| Children | PropertyDeclaration | L14–14 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> Drilling.UI.Views.CManualInspectionResultBrowserNode.Children |
| get_Children | GetAccessorDeclaration | L14–14 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> Drilling.UI.Views.CManualInspectionResultBrowserNode.Children.get |
| set_Children | InitAccessorDeclaration | L14–14 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Children.init |
| IsDirectory | PropertyDeclaration | L15–15 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsDirectory |
| IsExpanded | PropertyDeclaration | L16–16 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsExpanded |
| get_IsExpanded | GetAccessorDeclaration | L16–16 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsExpanded.get |
| set_IsExpanded | SetAccessorDeclaration | L16–16 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.IsExpanded.set |
| IsSelected | PropertyDeclaration | L17–17 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsSelected |
| get_IsSelected | GetAccessorDeclaration | L17–17 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsSelected.get |
| set_IsSelected | SetAccessorDeclaration | L17–17 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.IsSelected.set |
| _selected | FieldDeclaration | L25–25 | Drilling.UI.Views.CManualInspectionResultBrowserNode? Drilling.UI.Views.CManualInspectionResultBrowser._selected |
| _choice | FieldDeclaration | L26–26 | Drilling.UI.Views.CManualInspectionResultBrowserChoice? Drilling.UI.Views.CManualInspectionResultBrowser._choice |
| .ctor | ConstructorDeclaration | L28–38 | Drilling.UI.Views.CManualInspectionResultBrowser.CManualInspectionResultBrowser(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string, bool) |
| Show | MethodDeclaration | L40–51 | Drilling.UI.Views.CManualInspectionResultBrowserChoice? Drilling.UI.Views.CManualInspectionResultBrowser.Show(Window?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string, bool) |
| BuildTree | MethodDeclaration | L53–118 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> Drilling.UI.Views.CManualInspectionResultBrowser.BuildTree(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string) |
| Origin | MethodDeclaration | L120–124 | (string Source, string Type) Drilling.UI.Views.CManualInspectionResultBrowser.Origin(Drilling.UI.Views.CManualInspectionUiResultFile) |
| InferType | MethodDeclaration | L126–137 | string Drilling.UI.Views.CManualInspectionResultBrowser.InferType(string) |
| SourceOrder | MethodDeclaration | L139–145 | int Drilling.UI.Views.CManualInspectionResultBrowser.SourceOrder(string) |
| TypeOrder | MethodDeclaration | L147–157 | int Drilling.UI.Views.CManualInspectionResultBrowser.TypeOrder(string) |
| DisplayName | MethodDeclaration | L159–159 | string Drilling.UI.Views.CManualInspectionResultBrowser.DisplayName(string) |
| Fallback | MethodDeclaration | L160–160 | string Drilling.UI.Views.CManualInspectionResultBrowser.Fallback(string?, string) |
| FileName | MethodDeclaration | L161–162 | string Drilling.UI.Views.CManualInspectionResultBrowser.FileName(Drilling.UI.Views.CManualInspectionUiResultFile) |
| ResultTree_SelectedItemChanged | MethodDeclaration | L164–171 | void Drilling.UI.Views.CManualInspectionResultBrowser.ResultTree_SelectedItemChanged(object, RoutedPropertyChangedEventArgs<object>) |
| ResultTree_MouseDoubleClick | MethodDeclaration | L173–177 | void Drilling.UI.Views.CManualInspectionResultBrowser.ResultTree_MouseDoubleClick(object, MouseButtonEventArgs) |
| Open_Click | MethodDeclaration | L179–183 | void Drilling.UI.Views.CManualInspectionResultBrowser.Open_Click(object, RoutedEventArgs) |
| CurrentResult_Click | MethodDeclaration | L185–186 | void Drilling.UI.Views.CManualInspectionResultBrowser.CurrentResult_Click(object, RoutedEventArgs) |
| Browse_Click | MethodDeclaration | L188–189 | void Drilling.UI.Views.CManualInspectionResultBrowser.Browse_Click(object, RoutedEventArgs) |
| Cancel_Click | MethodDeclaration | L191–191 | void Drilling.UI.Views.CManualInspectionResultBrowser.Cancel_Click(object, RoutedEventArgs) |
| Complete | MethodDeclaration | L193–197 | void Drilling.UI.Views.CManualInspectionResultBrowser.Complete(Drilling.UI.Views.CManualInspectionResultBrowserChoice) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Name` · L10–10

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Name |
| 접근/수식자 | Public / public, required |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Name` · L10–10

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Name.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Name` · L10–10

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Name.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Detail` · L11–11

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Detail |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Detail` · L11–11

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Detail.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Detail` · L11–11

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Detail.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Path` · L12–12

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Path |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Path` · L12–12

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.Path.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Path` · L12–12

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Path.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ToolTip` · L13–13

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowserNode.ToolTip |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Path) |
| 13 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(Path) ? Name : Path |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Children` · L14–14

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> Drilling.UI.Views.CManualInspectionResultBrowserNode.Children |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Children` · L14–14

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> Drilling.UI.Views.CManualInspectionResultBrowserNode.Children.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Children` · L14–14

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.Children.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsDirectory` · L15–15

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(Path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsExpanded` · L16–16

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsExpanded |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsExpanded` · L16–16

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsExpanded.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsExpanded` · L16–16

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.IsExpanded.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSelected` · L17–17

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsSelected |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsSelected` · L17–17

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Views.CManualInspectionResultBrowserNode.IsSelected.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsSelected` · L17–17

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowserNode.IsSelected.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:136:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selected` · L25–25

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionResultBrowserNode? Drilling.UI.Views.CManualInspectionResultBrowser._selected |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionResultBrowserNode? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_choice` · L26–26

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionResultBrowserChoice? Drilling.UI.Views.CManualInspectionResultBrowser._choice |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionResultBrowserChoice? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L28–38

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:28–38](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L28-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionResultBrowser.CManualInspectionResultBrowser(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string, bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> | None | False /  |
| recipeId | string | None | False /  |
| selectedPath | string | None | False /  |
| canReturnToCurrent | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L47-L47) | new CManualInspectionResultBrowser | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 34 | InitializeComponent | unresolved | None |
| 35 | BuildTree | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> Drilling.UI.Views.CManualInspectionResultBrowser.BuildTree(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:53 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 35 | assignment | 값을 대상에 대입합니다: ResultTree.ItemsSource = BuildTree(results, recipeId, selectedPath) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildTree(results, recipeId, selectedPath) |
| 36 | assignment | 값을 대상에 대입합니다: ResultCountText.Text = $"{results.Count:N0}개" |
| 37 | assignment | 값을 대상에 대입합니다: CurrentResultButton.IsEnabled = canReturnToCurrent |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Show` · L40–51

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:40–51](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L40-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionResultBrowserChoice? Drilling.UI.Views.CManualInspectionResultBrowser.Show(Window?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionResultBrowserChoice? |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | Window? | None | False /  |
| results | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> | None | False /  |
| recipeId | string | None | False /  |
| selectedPath | string | None | False /  |
| canReturnToCurrent | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 47 | new CManualInspectionResultBrowser | resolved | Drilling.UI.Views.CManualInspectionResultBrowser.CManualInspectionResultBrowser(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string, bool) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:28 |
| 50 | dialog.ShowDialog | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowser(results, recipeId, selectedPath, canReturnToCurrent) |
| 47 | local-declaration | 지역 변수를 선언합니다: var dialog = new CManualInspectionResultBrowser(results, recipeId, selectedPath, canReturnToCurrent); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: dialog = new CManualInspectionResultBrowser(results, recipeId, selectedPath, canReturnToCurrent) |
| 48 | if | 조건에 따라 분기합니다: if (owner is not null) |
| 49 | assignment | 값을 대상에 대입합니다: dialog.Owner = owner |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dialog.ShowDialog() |
| 50 | conditional-expression | 조건에 따라 결과식을 선택합니다: dialog.ShowDialog() == true ? dialog._choice : null |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return dialog.ShowDialog() == true ? dialog._choice : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Show"]
 N0["L48 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildTree` · L53–118

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:53–118](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L53-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> Drilling.UI.Views.CManualInspectionResultBrowser.BuildTree(System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile>, string, string) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionResultBrowserNode> |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| results | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CManualInspectionUiResultFile> | None | False /  |
| recipeId | string | None | False /  |
| selectedPath | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L35-L35) | BuildTree | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 58 | recipeId.Trim | resolved | string string.Trim() |
| 59 | results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(source => { var types = source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(g… | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionResultBrowserNode>.ToArray<Drilling.UI.Views.CManualInspectionResultBrowserNode>() |
| 59 | results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionResultBrowserNode> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>>.Select<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, Drilling.UI.Views.CManualInspectionResultBrowserNode>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, Drilling.UI.Views.CManualInspectionResultBrowserNode>) |
| 59 | results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>>.ThenBy<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, string>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, string>, System.Collections.Generic.IComparer<string>?) |
| 59 | results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>>.OrderBy<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, int>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, int>) |
| 59 | results .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile>.GroupBy<Drilling.UI.Views.CManualInspectionUiResultFile, string>(System.Func<Drilling.UI.Views.CManualInspectionUiResultFile, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 60 | Origin | resolved | (string Source, string Type) Drilling.UI.Views.CManualInspectionResultBrowser.Origin(Drilling.UI.Views.CManualInspectionUiResultFile) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:120 |
| 61 | SourceOrder | resolved | int Drilling.UI.Views.CManualInspectionResultBrowser.SourceOrder(string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:139 |
| 65 | source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(type => { var files = type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) .Select(result => new … | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionResultBrowserNode>.ToArray<Drilling.UI.Views.CManualInspectionResultBrowserNode>() |
| 65 | source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionResultBrowserNode> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>>.Select<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, Drilling.UI.Views.CManualInspectionResultBrowserNode>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, Drilling.UI.Views.CManualInspectionResultBrowserNode>) |
| 65 | source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>> System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>>.ThenBy<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, string>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, string>, System.Collections.Generic.IComparer<string>?) |
| 65 | source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>> System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>>.OrderBy<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, int>(System.Func<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>, int>) |
| 65 | source .GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<string, Drilling.UI.Views.CManualInspectionUiResultFile>> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile>.GroupBy<Drilling.UI.Views.CManualInspectionUiResultFile, string>(System.Func<Drilling.UI.Views.CManualInspectionUiResultFile, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 66 | Origin | resolved | (string Source, string Type) Drilling.UI.Views.CManualInspectionResultBrowser.Origin(Drilling.UI.Views.CManualInspectionUiResultFile) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:120 |
| 67 | TypeOrder | resolved | int Drilling.UI.Views.CManualInspectionResultBrowser.TypeOrder(string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:147 |
| 71 | type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) .Select(result => new CManualInspectionResultBrowserNode { Name = FileName(result), Detail = $"{result.SavedAt.ToLocalTime():yyyy-MM-dd HH:mm:ss} · {Fallback(result.GlassId, "NO GLASS")}", Path = result.Path, IsSelected = string.Equals… | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionResultBrowserNode>.ToArray<Drilling.UI.Views.CManualInspectionResultBrowserNode>() |
| 71 | type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) .Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionResultBrowserNode> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile>.Select<Drilling.UI.Views.CManualInspectionUiResultFile, Drilling.UI.Views.CManualInspectionResultBrowserNode>(System.Func<Drilling.UI.Views.CManualInspectionUiResultFile, Drilling.UI.Views.CManualInspectionResultBrowserNode>) |
| 71 | type .OrderByDescending(result => result.SavedAt) .ThenBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile> System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile>.ThenBy<Drilling.UI.Views.CManualInspectionUiResultFile, string>(System.Func<Drilling.UI.Views.CManualInspectionUiResultFile, string>, System.Collections.Generic.IComparer<string>?) |
| 71 | type .OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile>.OrderByDescending<Drilling.UI.Views.CManualInspectionUiResultFile, System.DateTimeOffset>(System.Func<Drilling.UI.Views.CManualInspectionUiResultFile, System.DateTimeOffset>) |
| 74 | new CManualInspectionResultBrowserNode | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode.CManualInspectionResultBrowserNode() · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:8 |
| 76 | FileName | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.FileName(Drilling.UI.Views.CManualInspectionUiResultFile) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:161 |
| 77 | result.SavedAt.ToLocalTime | resolved | System.DateTimeOffset System.DateTimeOffset.ToLocalTime() |
| 77 | Fallback | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.Fallback(string?, string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:160 |
| 79 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 82 | new CManualInspectionResultBrowserNode | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode.CManualInspectionResultBrowserNode() · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:8 |
| 84 | DisplayName | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.DisplayName(string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:159 |
| 87 | files.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionResultBrowserNode>.Any<Drilling.UI.Views.CManualInspectionResultBrowserNode>(System.Func<Drilling.UI.Views.CManualInspectionResultBrowserNode, bool>) |
| 91 | new CManualInspectionResultBrowserNode | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode.CManualInspectionResultBrowserNode() · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:8 |
| 94 | source.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile>.Count<Drilling.UI.Views.CManualInspectionUiResultFile>() |
| 98 | new CManualInspectionResultBrowserNode | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode.CManualInspectionResultBrowserNode() · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:8 |
| 100 | DisplayName | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.DisplayName(string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:159 |
| 101 | source.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiResultFile>.Count<Drilling.UI.Views.CManualInspectionUiResultFile>() |
| 110 | new CManualInspectionResultBrowserNode | resolved | Drilling.UI.Views.CManualInspectionResultBrowserNode.CManualInspectionResultBrowserNode() · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:8 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(recipeId) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Trim() |
| 58 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(recipeId) ? "NO RECIPE" : recipeId.Trim() |
| 58 | local-declaration | 지역 변수를 선언합니다: var recipeName = string.IsNullOrWhiteSpace(recipeId) ? "NO RECIPE" : recipeId.Trim(); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: recipeName = string.IsNullOrWhiteSpace(recipeId) ? "NO RECIPE" : recipeId.Trim() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(source => { var types = … |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(source => { var types = … |
| 59 | local-declaration | 지역 변수를 선언합니다: var sources = results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(source => { var type |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: sources = results .GroupBy(result => Origin(result).Source, StringComparer.OrdinalIgnoreCase) .OrderBy(group => SourceOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(source => { var types =  |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Origin(result) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SourceOrder(group.Key) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(type => { var files = type .O… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(type => { var files = type .O… |
| 65 | local-declaration | 지역 변수를 선언합니다: var types = source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(type => { var files = type  |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: types = source .GroupBy(result => Origin(result).Type, StringComparer.OrdinalIgnoreCase) .OrderBy(group => TypeOrder(group.Key)) .ThenBy(group => group.Key, StringComparer.OrdinalIgnoreCase) .Select(type => { var files = type .Ord |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Origin(result) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TypeOrder(group.Key) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type .OrderByDescending(result => result.SavedAt) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) .Select(result => new CManualInspectionResultBrowserNode { Name = FileName(result), Detail = $"{result.Sa… |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) .Select(result => new CManualInspectionResultBrowserNode { Name = FileName(result), Detail = $"{result.Sa… |
| 71 | local-declaration | 지역 변수를 선언합니다: var files = type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) .Select(result => new CManualInspectionResultBrowserNode { Name = FileName(result), Detail = $"{result. |
| 71 | variable-initializer | 변수의 초기값을 지정합니다: files = type .OrderByDescending(result => result.SavedAt) .ThenBy(result => result.Path, StringComparer.OrdinalIgnoreCase) .Select(result => new CManualInspectionResultBrowserNode { Name = FileName(result), Detail = $"{result.Save |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserNode { Name = FileName(result), Detail = $"{result.SavedAt.ToLocalTime():yyyy-MM-dd HH:mm:ss} · {Fallback(result.GlassId, "NO GLASS")}", Path = result.Path, IsSelected = string.Equals(re… |
| 76 | assignment | 값을 대상에 대입합니다: Name = FileName(result) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FileName(result) |
| 77 | assignment | 값을 대상에 대입합니다: Detail = $"{result.SavedAt.ToLocalTime():yyyy-MM-dd HH:mm:ss} · {Fallback(result.GlassId, "NO GLASS")}" |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: result.SavedAt.ToLocalTime() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fallback(result.GlassId, "NO GLASS") |
| 78 | assignment | 값을 대상에 대입합니다: Path = result.Path |
| 79 | assignment | 값을 대상에 대입합니다: IsSelected = string.Equals(result.Path, selectedPath, StringComparison.OrdinalIgnoreCase) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(result.Path, selectedPath, StringComparison.OrdinalIgnoreCase) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserNode { Name = DisplayName(type.Key), Detail = $"{files.Length:N0}", Children = files, IsExpanded = files.Any(file => file.IsSelected) } |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return new CManualInspectionResultBrowserNode { Name = DisplayName(type.Key), Detail = $"{files.Length:N0}", Children = files, IsExpanded = files.Any(file => file.IsSelected) }; |
| 84 | assignment | 값을 대상에 대입합니다: Name = DisplayName(type.Key) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayName(type.Key) |
| 85 | assignment | 값을 대상에 대입합니다: Detail = $"{files.Length:N0}" |
| 86 | assignment | 값을 대상에 대입합니다: Children = files |
| 87 | assignment | 값을 대상에 대입합니다: IsExpanded = files.Any(file => file.IsSelected) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Any(file => file.IsSelected) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserNode { Name = recipeName, Detail = $"{source.Count():N0}", Children = types, IsExpanded = true } |
| 91 | local-declaration | 지역 변수를 선언합니다: var recipe = new CManualInspectionResultBrowserNode { Name = recipeName, Detail = $"{source.Count():N0}", Children = types, IsExpanded = true }; |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: recipe = new CManualInspectionResultBrowserNode { Name = recipeName, Detail = $"{source.Count():N0}", Children = types, IsExpanded = true } |
| 93 | assignment | 값을 대상에 대입합니다: Name = recipeName |
| 94 | assignment | 값을 대상에 대입합니다: Detail = $"{source.Count():N0}" |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Count() |
| 95 | assignment | 값을 대상에 대입합니다: Children = types |
| 96 | assignment | 값을 대상에 대입합니다: IsExpanded = true |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserNode { Name = DisplayName(source.Key), Detail = $"{source.Count():N0}", Children = [recipe], IsExpanded = true } |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return new CManualInspectionResultBrowserNode { Name = DisplayName(source.Key), Detail = $"{source.Count():N0}", Children = [recipe], IsExpanded = true }; |
| 100 | assignment | 값을 대상에 대입합니다: Name = DisplayName(source.Key) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisplayName(source.Key) |
| 101 | assignment | 값을 대상에 대입합니다: Detail = $"{source.Count():N0}" |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Count() |
| 102 | assignment | 값을 대상에 대입합니다: Children = [recipe] |
| 103 | assignment | 값을 대상에 대입합니다: IsExpanded = true |
| 108 | return | 호출자에게 값 또는 제어를 반환합니다: return [ new CManualInspectionResultBrowserNode { Name = "REVIEW RESULTS", Detail = $"{results.Count:N0}", Children = sources, IsExpanded = true } ]; |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserNode { Name = "REVIEW RESULTS", Detail = $"{results.Count:N0}", Children = sources, IsExpanded = true } |
| 112 | assignment | 값을 대상에 대입합니다: Name = "REVIEW RESULTS" |
| 113 | assignment | 값을 대상에 대입합니다: Detail = $"{results.Count:N0}" |
| 114 | assignment | 값을 대상에 대입합니다: Children = sources |
| 115 | assignment | 값을 대상에 대입합니다: IsExpanded = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Origin` · L120–124

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:120–124](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L120-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string Source, string Type) Drilling.UI.Views.CManualInspectionResultBrowser.Origin(Drilling.UI.Views.CManualInspectionUiResultFile) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (string Source, string Type) |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| result | Drilling.UI.Views.CManualInspectionUiResultFile | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L60-L60) | Origin | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L66-L66) | Origin | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 122 | (result.Origin ?? "").Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 123 | Fallback | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.Fallback(string?, string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:160 |
| 123 | parts.ElementAtOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.ElementAtOrDefault<string>(int) |
| 123 | Fallback | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.Fallback(string?, string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:160 |
| 123 | parts.ElementAtOrDefault | resolved | string? System.Collections.Generic.IEnumerable<string>.ElementAtOrDefault<string>(int) |
| 123 | InferType | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.InferType(string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:126 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (result.Origin ?? "").Split('/', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 122 | local-declaration | 지역 변수를 선언합니다: var parts = (result.Origin ?? "").Split('/', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: parts = (result.Origin ?? "").Split('/', StringSplitOptions.TrimEntries &#124; StringSplitOptions.RemoveEmptyEntries) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fallback(parts.ElementAtOrDefault(0), "OTHER") |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parts.ElementAtOrDefault(0) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fallback(parts.ElementAtOrDefault(1), InferType(result.Path)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parts.ElementAtOrDefault(1) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InferType(result.Path) |
| 123 | return | 호출자에게 값 또는 제어를 반환합니다: return (Fallback(parts.ElementAtOrDefault(0), "OTHER"), Fallback(parts.ElementAtOrDefault(1), InferType(result.Path))); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `InferType` · L126–137

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:126–137](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L126-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowser.InferType(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L123-L123) | InferType | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 129 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 131 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 132 | TypeOrder | resolved | int Drilling.UI.Views.CManualInspectionResultBrowser.TypeOrder(string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:147 |
| 134 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(path) |
| 128 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(path); |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(path) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(directory) |
| 129 | while | 조건을 먼저 확인하며 반복합니다: while (!string.IsNullOrWhiteSpace(directory)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(directory) |
| 131 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileName(directory); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileName(directory) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TypeOrder(name) |
| 132 | if | 조건에 따라 분기합니다: if (TypeOrder(name) < int.MaxValue) |
| 133 | return | 호출자에게 값 또는 제어를 반환합니다: return name; |
| 134 | assignment | 값을 대상에 대입합니다: directory = Path.GetDirectoryName(directory) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(directory) |
| 136 | return | 호출자에게 값 또는 제어를 반환합니다: return "RESULT"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["InferType"]
 N0["L129 while"]
 M -->|포함| N0
 N1["L132 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SourceOrder` · L139–145

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:139–145](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L139-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionResultBrowser.SourceOrder(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L61-L61) | SourceOrder | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 139 | source.Trim().Replace(' ', '_').ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 139 | source.Trim().Replace | resolved | string string.Replace(char, char) |
| 139 | source.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Trim().Replace(' ', '_').ToUpperInvariant() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Trim().Replace(' ', '_') |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Trim() |
| 139 | switch-expression | 값별 결과식을 선택합니다: source.Trim().Replace(' ', '_').ToUpperInvariant() switch { "MANUAL" => 0, "AUTO" => 1, "ZERO_DEFENCE" => 2, _ => int.MaxValue } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SourceOrder"]
 N0["L139 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TypeOrder` · L147–157

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:147–157](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L147-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Views.CManualInspectionResultBrowser.TypeOrder(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| type | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L67-L67) | TypeOrder | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L132-L132) | TypeOrder | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | type.Trim().Replace(' ', '_').ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 147 | type.Trim().Replace | resolved | string string.Replace(char, char) |
| 147 | type.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.Trim().Replace(' ', '_').ToUpperInvariant() |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.Trim().Replace(' ', '_') |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: type.Trim() |
| 147 | switch-expression | 값별 결과식을 선택합니다: type.Trim().Replace(' ', '_').ToUpperInvariant() switch { "ALL_SHOT" => 0, "ONE_SHOT" => 1, "ONE_LINE" => 2, "BEAM_INSPECTION" => 3, "ROUGH" => 4, "FINE" => 5, "AUTO" => 6, _ => int.MaxValue } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TypeOrder"]
 N0["L147 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisplayName` · L159–159

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:159–159](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L159-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowser.DisplayName(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L84-L84) | DisplayName | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L100-L100) | DisplayName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 159 | value.Trim().Replace('_', ' ').ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 159 | value.Trim().Replace | resolved | string string.Replace(char, char) |
| 159 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().Replace('_', ' ').ToUpperInvariant() |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().Replace('_', ' ') |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Fallback` · L160–160

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L160-L160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowser.Fallback(string?, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |
| fallback | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L77-L77) | Fallback | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L123-L123) | Fallback | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L123-L123) | Fallback | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L162-L162) | Fallback | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 160 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 160 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 160 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(value) ? fallback : value.Trim() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FileName` · L161–162

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:161–162](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L161-L162)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Views.CManualInspectionResultBrowser.FileName(Drilling.UI.Views.CManualInspectionUiResultFile) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| result | Drilling.UI.Views.CManualInspectionUiResultFile | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L76-L76) | FileName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 162 | Fallback | resolved | string Drilling.UI.Views.CManualInspectionResultBrowser.Fallback(string?, string) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:160 |
| 162 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fallback(Path.GetFileName(result.Path), result.DisplayText) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(result.Path) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultTree_SelectedItemChanged` · L164–171

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:164–171](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L164-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowser.ResultTree_SelectedItemChanged(object, RoutedPropertyChangedEventArgs<object>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedPropertyChangedEventArgs<object> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 167 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 168 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 166 | assignment | 값을 대상에 대입합니다: _selected = e.NewValue as CManualInspectionResultBrowserNode |
| 167 | assignment | 값을 대상에 대입합니다: OpenButton.IsEnabled = !string.IsNullOrWhiteSpace(_selected?.Path) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_selected?.Path) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_selected?.Path) |
| 168 | assignment | 값을 대상에 대입합니다: SelectedPathText.Text = !string.IsNullOrWhiteSpace(_selected?.Path) ? _selected.Path : _selected?.Name ?? "검사 결과 파일을 선택하세요." |
| 168 | conditional-expression | 조건에 따라 결과식을 선택합니다: !string.IsNullOrWhiteSpace(_selected?.Path) ? _selected.Path : _selected?.Name ?? "검사 결과 파일을 선택하세요." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResultTree_MouseDoubleClick` · L173–177

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:173–177](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L173-L177)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowser.ResultTree_MouseDoubleClick(object, MouseButtonEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | MouseButtonEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 176 | Complete | resolved | void Drilling.UI.Views.CManualInspectionResultBrowser.Complete(Drilling.UI.Views.CManualInspectionResultBrowserChoice) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:193 |
| 176 | new CManualInspectionResultBrowserChoice | resolved | Drilling.UI.Views.CManualInspectionResultBrowserChoice.CManualInspectionResultBrowserChoice(string?, bool, bool) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 175 | if | 조건에 따라 분기합니다: if (OpenButton.IsEnabled) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Complete(new CManualInspectionResultBrowserChoice(_selected!.Path, false, false)) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserChoice(_selected!.Path, false, false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResultTree_MouseDoubleClick"]
 N0["L175 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Open_Click` · L179–183

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:179–183](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L179-L183)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowser.Open_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 181 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 182 | Complete | resolved | void Drilling.UI.Views.CManualInspectionResultBrowser.Complete(Drilling.UI.Views.CManualInspectionResultBrowserChoice) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:193 |
| 182 | new CManualInspectionResultBrowserChoice | resolved | Drilling.UI.Views.CManualInspectionResultBrowserChoice.CManualInspectionResultBrowserChoice(string?, bool, bool) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(_selected?.Path) |
| 181 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(_selected?.Path)) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Complete(new CManualInspectionResultBrowserChoice(_selected.Path, false, false)) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserChoice(_selected.Path, false, false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Open_Click"]
 N0["L181 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CurrentResult_Click` · L185–186

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:185–186](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L185-L186)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowser.CurrentResult_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | Complete | resolved | void Drilling.UI.Views.CManualInspectionResultBrowser.Complete(Drilling.UI.Views.CManualInspectionResultBrowserChoice) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:193 |
| 186 | new CManualInspectionResultBrowserChoice | resolved | Drilling.UI.Views.CManualInspectionResultBrowserChoice.CManualInspectionResultBrowserChoice(string?, bool, bool) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Complete(new CManualInspectionResultBrowserChoice(null, true, false)) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserChoice(null, true, false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Browse_Click` · L188–189

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:188–189](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L188-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowser.Browse_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 189 | Complete | resolved | void Drilling.UI.Views.CManualInspectionResultBrowser.Complete(Drilling.UI.Views.CManualInspectionResultBrowserChoice) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:193 |
| 189 | new CManualInspectionResultBrowserChoice | resolved | Drilling.UI.Views.CManualInspectionResultBrowserChoice.CManualInspectionResultBrowserChoice(string?, bool, bool) · Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Complete(new CManualInspectionResultBrowserChoice(null, false, true)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionResultBrowserChoice(null, false, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Cancel_Click` · L191–191

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:191–191](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L191-L191)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowser.Cancel_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 191 | Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Complete` · L193–197

[Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:193–197](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L193-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Views.CManualInspectionResultBrowser.Complete(Drilling.UI.Views.CManualInspectionResultBrowserChoice) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:869:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| choice | Drilling.UI.Views.CManualInspectionResultBrowserChoice | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L176-L176) | Complete | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:182–182](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L182-L182) | Complete | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L186-L186) | Complete | False |
| [Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs#L189-L189) | Complete | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 195 | assignment | 값을 대상에 대입합니다: _choice = choice |
| 196 | assignment | 값을 대상에 대입합니다: DialogResult = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Views/CManualInspectionResultBrowser.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
