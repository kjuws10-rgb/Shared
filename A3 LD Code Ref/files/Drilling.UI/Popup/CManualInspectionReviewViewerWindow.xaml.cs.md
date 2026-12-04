# Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | a3e3a7a295205869a86c8c43a42481b62a7ed8a8b073434b5bc46cd4797e8d01 |
| 파일 분류 | code |
| 원본 크기/행 | 5,083 bytes / 116 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../diagrams/files/7ee84f6cb4fa3840077e.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionReviewViewerWindow | ClassDeclaration | 12–116 | CManualInspectionReviewViewerWindow: Window, INotifyPropertyChanged |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _provider | FieldDeclaration | L14–14 | Drilling.UI.Views.ISampleInspectionPreviewProvider Drilling.UI.Popup.CManualInspectionReviewViewerWindow._provider |
| _cameraTimer | FieldDeclaration | L15–18 | DispatcherTimer Drilling.UI.Popup.CManualInspectionReviewViewerWindow._cameraTimer |
| _request | FieldDeclaration | L19–19 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Popup.CManualInspectionReviewViewerWindow._request |
| _lastMotion | FieldDeclaration | L20–20 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Popup.CManualInspectionReviewViewerWindow._lastMotion |
| _selectedCellNo | FieldDeclaration | L21–21 | int Drilling.UI.Popup.CManualInspectionReviewViewerWindow._selectedCellNo |
| _glassImage | FieldDeclaration | L22–22 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow._glassImage |
| _overlayImage | FieldDeclaration | L23–23 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow._overlayImage |
| _cellLabels | FieldDeclaration | L24–24 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> Drilling.UI.Popup.CManualInspectionReviewViewerWindow._cellLabels |
| _shotRows | FieldDeclaration | L25–25 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Popup.CManualInspectionReviewViewerWindow._shotRows |
| _summary | FieldDeclaration | L26–26 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow._summary |
| _shotViewTitle | FieldDeclaration | L27–27 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow._shotViewTitle |
| _hasShotRows | FieldDeclaration | L28–28 | bool Drilling.UI.Popup.CManualInspectionReviewViewerWindow._hasShotRows |
| .ctor | ConstructorDeclaration | L30–53 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CManualInspectionReviewViewerWindow(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| PropertyChanged | EventFieldDeclaration | L55–55 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.PropertyChanged |
| ReviewViewerCamera | PropertyDeclaration | L56–56 | object Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ReviewViewerCamera |
| GlassImage | PropertyDeclaration | L57–57 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassImage |
| get_GlassImage | GetAccessorDeclaration | L57–57 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassImage.get |
| set_GlassImage | SetAccessorDeclaration | L57–57 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassImage.set |
| OverlayImage | PropertyDeclaration | L58–58 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.OverlayImage |
| get_OverlayImage | GetAccessorDeclaration | L58–58 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.OverlayImage.get |
| set_OverlayImage | SetAccessorDeclaration | L58–58 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.OverlayImage.set |
| CellLabels | PropertyDeclaration | L59–59 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellLabels |
| get_CellLabels | GetAccessorDeclaration | L59–59 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellLabels.get |
| set_CellLabels | SetAccessorDeclaration | L59–59 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellLabels.set |
| ShotRows | PropertyDeclaration | L60–60 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotRows |
| get_ShotRows | GetAccessorDeclaration | L60–60 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotRows.get |
| set_ShotRows | SetAccessorDeclaration | L60–60 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotRows.set |
| Summary | PropertyDeclaration | L61–61 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Summary |
| get_Summary | GetAccessorDeclaration | L61–61 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Summary.get |
| set_Summary | SetAccessorDeclaration | L61–61 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Summary.set |
| ShotViewTitle | PropertyDeclaration | L62–62 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotViewTitle |
| get_ShotViewTitle | GetAccessorDeclaration | L62–62 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotViewTitle.get |
| set_ShotViewTitle | SetAccessorDeclaration | L62–62 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotViewTitle.set |
| HasShotRows | PropertyDeclaration | L63–63 | bool Drilling.UI.Popup.CManualInspectionReviewViewerWindow.HasShotRows |
| get_HasShotRows | GetAccessorDeclaration | L63–63 | bool Drilling.UI.Popup.CManualInspectionReviewViewerWindow.HasShotRows.get |
| set_HasShotRows | SetAccessorDeclaration | L63–63 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.HasShotRows.set |
| UpdateRequest | MethodDeclaration | L65–71 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| RefreshSnapshot | MethodDeclaration | L73–88 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshSnapshot(bool) |
| CellButton_Click | MethodDeclaration | L90–96 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellButton_Click(object, RoutedEventArgs) |
| GlassPreviewViewport_SizeChanged | MethodDeclaration | L98–98 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassPreviewViewport_SizeChanged(object, SizeChangedEventArgs) |
| RefreshCamera | MethodDeclaration | L100–106 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshCamera() |
| CloseButton_Click | MethodDeclaration | L108–108 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CloseButton_Click(object, RoutedEventArgs) |
| Set | MethodDeclaration | L110–115 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<T>(ref T, T, string?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_provider` · L14–14

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.ISampleInspectionPreviewProvider Drilling.UI.Popup.CManualInspectionReviewViewerWindow._provider |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Views.ISampleInspectionPreviewProvider |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cameraTimer` · L15–18

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:15–18](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L15-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Popup.CManualInspectionReviewViewerWindow._cameraTimer |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | new | unresolved | None |
| 17 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(DispatcherPriority.Background) { Interval = TimeSpan.FromMilliseconds(200) } |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: _cameraTimer = new(DispatcherPriority.Background) { Interval = TimeSpan.FromMilliseconds(200) } |
| 17 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(200) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(200) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_request` · L19–19

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleInspectionPreviewRequest Drilling.UI.Popup.CManualInspectionReviewViewerWindow._request |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleInspectionPreviewRequest |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastMotion` · L20–20

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleResultMotionProgress? Drilling.UI.Popup.CManualInspectionReviewViewerWindow._lastMotion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CSampleResultMotionProgress? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_selectedCellNo` · L21–21

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Popup.CManualInspectionReviewViewerWindow._selectedCellNo |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_glassImage` · L22–22

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow._glassImage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_overlayImage` · L23–23

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow._overlayImage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cellLabels` · L24–24

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> Drilling.UI.Popup.CManualInspectionReviewViewerWindow._cellLabels |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: _cellLabels = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shotRows` · L25–25

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Popup.CManualInspectionReviewViewerWindow._shotRows |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: _shotRows = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_summary` · L26–26

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow._summary |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: _summary = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shotViewTitle` · L27–27

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow._shotViewTitle |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: _shotViewTitle = "SHOT VIEW" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_hasShotRows` · L28–28

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CManualInspectionReviewViewerWindow._hasShotRows |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L30–53

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:30–53](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L30-L53)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CManualInspectionReviewViewerWindow(Drilling.UI.Views.ISampleInspectionPreviewProvider, Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| provider | Drilling.UI.Views.ISampleInspectionPreviewProvider | None | False /  |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| selectedCellNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1094–1097](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1094-L1097) | new CManualInspectionReviewViewerWindow | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | new ArgumentNullException | resolved | System.ArgumentNullException.ArgumentNullException(string?) |
| 35 | nameof | unresolved | None |
| 36 | new ArgumentNullException | resolved | System.ArgumentNullException.ArgumentNullException(string?) |
| 36 | nameof | unresolved | None |
| 38 | InitializeComponent | unresolved | None |
| 42 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 43 | RefreshSnapshot | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshSnapshot(bool) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:73 |
| 44 | RefreshCamera | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshCamera() · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:100 |
| 48 | RefreshSnapshot | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshSnapshot(bool) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:73 |
| 49 | RefreshCamera | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshCamera() · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:100 |
| 50 | _cameraTimer.Start | unresolved | None |
| 52 | _cameraTimer.Stop | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | assignment | 값을 대상에 대입합니다: _provider = provider ?? throw new ArgumentNullException(nameof(provider)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentNullException(nameof(provider)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(provider) |
| 35 | throw | 예외를 발생/전달합니다: throw new ArgumentNullException(nameof(provider)) |
| 36 | assignment | 값을 대상에 대입합니다: _request = request ?? throw new ArgumentNullException(nameof(request)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentNullException(nameof(request)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(request) |
| 36 | throw | 예외를 발생/전달합니다: throw new ArgumentNullException(nameof(request)) |
| 37 | assignment | 값을 대상에 대입합니다: _selectedCellNo = selectedCellNo |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: InitializeComponent() |
| 39 | assignment | 값을 대상에 대입합니다: DataContext = this |
| 40 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _cameraTimer.Tick += (_, _) => { if (_request.Mode == "RESULT EDIT" && !ReferenceEquals(_lastMotion, _provider.SampleResultMotion)) RefreshSnapshot(followActiveShot: true); RefreshCamera(); } |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_lastMotion, _provider.SampleResultMotion) |
| 42 | if | 조건에 따라 분기합니다: if (_request.Mode == "RESULT EDIT" && !ReferenceEquals(_lastMotion, _provider.SampleResultMotion)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSnapshot(followActiveShot: true) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCamera() |
| 46 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Loaded += (_, _) => { RefreshSnapshot(followActiveShot: true); RefreshCamera(); _cameraTimer.Start(); } |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSnapshot(followActiveShot: true) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCamera() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cameraTimer.Start() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _cameraTimer.Stop() |
| 52 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: Closed += (_, _) => _cameraTimer.Stop() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L42 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `PropertyChanged` · L55–55

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.PropertyChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.ComponentModel.PropertyChangedEventHandler? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReviewViewerCamera` · L56–56

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ReviewViewerCamera |
| 접근/수식자 | Public / public |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `GlassImage` · L57–57

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassImage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_GlassImage` · L57–57

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassImage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_GlassImage` · L57–57

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassImage.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | ImageSource? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 57 | Set | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<ImageSource?>(ref ImageSource?, ImageSource?, string?) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(ref _glassImage, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OverlayImage` · L58–58

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.OverlayImage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OverlayImage` · L58–58

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Popup.CManualInspectionReviewViewerWindow.OverlayImage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_OverlayImage` · L58–58

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L58-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.OverlayImage.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | ImageSource? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 58 | Set | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<ImageSource?>(ref ImageSource?, ImageSource?, string?) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(ref _overlayImage, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CellLabels` · L59–59

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellLabels |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CellLabels` · L59–59

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellLabels.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_CellLabels` · L59–59

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L59-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellLabels.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 59 | Set | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>>(ref System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleCellPreviewLabel>, string?) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(ref _cellLabels, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShotRows` · L60–60

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShotRows` · L60–60

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShotRows` · L60–60

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L60-L60)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotRows.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 60 | Set | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>>(ref System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_REVIEW_RUN_SHOT_MATRIX_ROW>, string?) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(ref _shotRows, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Summary` · L61–61

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Summary |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Summary` · L61–61

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Summary.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Summary` · L61–61

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L61-L61)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Summary.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 61 | Set | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<string>(ref string, string, string?) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(ref _summary, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ShotViewTitle` · L62–62

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotViewTitle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ShotViewTitle` · L62–62

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotViewTitle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ShotViewTitle` · L62–62

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L62-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.ShotViewTitle.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 62 | Set | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<string>(ref string, string, string?) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(ref _shotViewTitle, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasShotRows` · L63–63

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CManualInspectionReviewViewerWindow.HasShotRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasShotRows` · L63–63

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Popup.CManualInspectionReviewViewerWindow.HasShotRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_HasShotRows` · L63–63

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.HasShotRows.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 63 | Set | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<bool>(ref bool, bool, string?) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(ref _hasShotRows, value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateRequest` · L65–71

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:65–71](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L65-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.UpdateRequest(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| selectedCellNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1087–1087](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1087-L1087) | _reviewViewerWindow.UpdateRequest | False |
| [Drilling.UI/Views/CManualInspectionSampleView.xaml.cs:1125–1125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Views/CManualInspectionSampleView.xaml.cs#L1125-L1125) | viewer.UpdateRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 67 | new ArgumentNullException | resolved | System.ArgumentNullException.ArgumentNullException(string?) |
| 67 | nameof | unresolved | None |
| 69 | RefreshSnapshot | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshSnapshot(bool) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:73 |
| 70 | RefreshCamera | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshCamera() · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:100 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 67 | assignment | 값을 대상에 대입합니다: _request = request ?? throw new ArgumentNullException(nameof(request)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentNullException(nameof(request)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(request) |
| 67 | throw | 예외를 발생/전달합니다: throw new ArgumentNullException(nameof(request)) |
| 68 | assignment | 값을 대상에 대입합니다: _selectedCellNo = selectedCellNo |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSnapshot(followActiveShot: true) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCamera() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshSnapshot` · L73–88

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:73–88](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L73-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshSnapshot(bool) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| followActiveShot | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L43-L43) | RefreshSnapshot | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L48-L48) | RefreshSnapshot | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L69-L69) | RefreshSnapshot | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L94-L94) | RefreshSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 79 | _provider.BuildSampleReviewViewer | resolved · 동적 구현 선택 가능 | Drilling.UI.Views.CSampleReviewViewerSnapshot Drilling.UI.Views.ISampleInspectionPreviewProvider.BuildSampleReviewViewer(Drilling.UI.Views.CSampleInspectionPreviewRequest, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:102 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | conditional-expression | 조건에 따라 결과식을 선택합니다: _request.Mode == "RESULT EDIT" ? _provider.SampleResultMotion : null |
| 75 | local-declaration | 지역 변수를 선언합니다: var motion = _request.Mode == "RESULT EDIT" ? _provider.SampleResultMotion : null; |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: motion = _request.Mode == "RESULT EDIT" ? _provider.SampleResultMotion : null |
| 76 | if | 조건에 따라 분기합니다: if (followActiveShot && motion?.ActiveShot is { } shot && shot != _lastMotion?.ActiveShot) |
| 77 | assignment | 값을 대상에 대입합니다: _selectedCellNo = shot.CellNo |
| 78 | assignment | 값을 대상에 대입합니다: _lastMotion = motion |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _provider.BuildSampleReviewViewer(_request, _selectedCellNo) |
| 79 | local-declaration | 지역 변수를 선언합니다: var snapshot = _provider.BuildSampleReviewViewer(_request, _selectedCellNo); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = _provider.BuildSampleReviewViewer(_request, _selectedCellNo) |
| 80 | assignment | 값을 대상에 대입합니다: _selectedCellNo = snapshot.SelectedCellNo |
| 81 | assignment | 값을 대상에 대입합니다: GlassImage = snapshot.GlassImage |
| 82 | assignment | 값을 대상에 대입합니다: OverlayImage = snapshot.OverlayImage |
| 83 | assignment | 값을 대상에 대입합니다: CellLabels = snapshot.CellLabels |
| 84 | assignment | 값을 대상에 대입합니다: ShotRows = snapshot.ShotRows as IReadOnlyList<ST_REVIEW_RUN_SHOT_MATRIX_ROW> ?? [] |
| 85 | assignment | 값을 대상에 대입합니다: Summary = snapshot.Summary |
| 86 | assignment | 값을 대상에 대입합니다: ShotViewTitle = snapshot.ShotViewTitle |
| 87 | assignment | 값을 대상에 대입합니다: HasShotRows = snapshot.HasShotRows |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshSnapshot"]
 N0["L76 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CellButton_Click` · L90–96

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:90–96](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L90-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CellButton_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 94 | RefreshSnapshot | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshSnapshot(bool) · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:73 |
| 95 | RefreshCamera | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshCamera() · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:100 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | if | 조건에 따라 분기합니다: if (sender is not Button { Tag: int cellNo } &#124;&#124; cellNo <= 0 &#124;&#124; cellNo == _selectedCellNo) |
| 92 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 93 | assignment | 값을 대상에 대입합니다: _selectedCellNo = cellNo |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSnapshot() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCamera() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CellButton_Click"]
 N0["L92 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GlassPreviewViewport_SizeChanged` · L98–98

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L98-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.GlassPreviewViewport_SizeChanged(object, SizeChangedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | SizeChangedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 98 | RefreshCamera | resolved | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshCamera() · Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:100 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshCamera() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshCamera` · L100–106

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:100–106](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L100-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.RefreshCamera() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L44-L44) | RefreshCamera | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L49-L49) | RefreshCamera | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L70-L70) | RefreshCamera | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L95-L95) | RefreshCamera | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:98–98](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L98-L98) | RefreshCamera | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 103 | _provider.RefreshSampleReviewViewerCamera | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 102 | if | 조건에 따라 분기합니다: if (!IsLoaded) |
| 102 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _provider.RefreshSampleReviewViewerCamera( GlassPreviewViewport.ActualWidth, GlassPreviewViewport.ActualHeight) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshCamera"]
 N0["L102 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CloseButton_Click` · L108–108

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.CloseButton_Click(object, RoutedEventArgs) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sender | object | None | False /  |
| e | RoutedEventArgs | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 108 | Close | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Set` · L110–115

[Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:110–115](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L110-L115)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Popup.CManualInspectionReviewViewerWindow.Set<T>(ref T, T, string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:278:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| field | T | Ref | False /  |
| value | T | None | False /  |
| propertyName | string? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L57-L57) | Set | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L58-L58) | Set | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L59-L59) | Set | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L60-L60) | Set | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L61-L61) | Set | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L62-L62) | Set | False |
| [Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs#L63-L63) | Set | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 112 | EqualityComparer<T>.Default.Equals | resolved | bool System.Collections.Generic.EqualityComparer<T>.Equals(T?, T?) |
| 114 | .Invoke | resolved · 동적 구현 선택 가능 | void System.ComponentModel.PropertyChangedEventHandler.Invoke(object?, System.ComponentModel.PropertyChangedEventArgs) |
| 114 | new PropertyChangedEventArgs | resolved | System.ComponentModel.PropertyChangedEventArgs.PropertyChangedEventArgs(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EqualityComparer<T>.Default.Equals(field, value) |
| 112 | if | 조건에 따라 분기합니다: if (EqualityComparer<T>.Default.Equals(field, value)) |
| 112 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 113 | assignment | 값을 대상에 대입합니다: field = value |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new PropertyChangedEventArgs(propertyName)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new PropertyChangedEventArgs(propertyName) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Set"]
 N0["L112 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.UI/Popup/CManualInspectionReviewViewerWindow.xaml.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
