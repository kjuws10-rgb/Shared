# Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 643ca42558d183c75bd9650b427ea7942ff5456048314e6a05b8b126227da990 |
| 파일 분류 | code |
| 원본 크기/행 | 32,123 bytes / 669 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/1a19f32f123e498d32f5.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CRecipeCellPatternPreviewDrawing | ClassDeclaration | 7–669 | CRecipeCellPatternPreviewDrawing |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| CellMapPortraitDesignWidth | FieldDeclaration | L9–9 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapPortraitDesignWidth |
| CellMapPortraitDesignHeight | FieldDeclaration | L10–10 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapPortraitDesignHeight |
| CellMapLandscapeDesignWidth | FieldDeclaration | L11–11 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapLandscapeDesignWidth |
| CellMapLandscapeDesignHeight | FieldDeclaration | L12–12 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapLandscapeDesignHeight |
| ShotDetailDesignWidth | FieldDeclaration | L13–13 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ShotDetailDesignWidth |
| ShotDetailDesignHeight | FieldDeclaration | L14–14 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ShotDetailDesignHeight |
| CellMapPortraitRect | FieldDeclaration | L15–15 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapPortraitRect |
| CellMapLandscapeRect | FieldDeclaration | L16–16 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapLandscapeRect |
| ShotDetailRect | FieldDeclaration | L17–17 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ShotDetailRect |
| GetCellMapDesignWidth | MethodDeclaration | L18–21 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapDesignWidth(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| GetCellMapDesignHeight | MethodDeclaration | L23–26 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapDesignHeight(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| CreateCellMap | MethodDeclaration | L28–70 | ImageSource? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateCellMap(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA>, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>, Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW?) |
| CreateShotDetail | MethodDeclaration | L72–122 | ImageSource? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateShotDetail(double, int, System.Collections.Generic.IReadOnlyList<int>, bool) |
| TryResolveCellShotNo | MethodDeclaration | L124–139 | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryResolveCellShotNo(double, double, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, out int) |
| DrawMapGrid | MethodDeclaration | L141–157 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMapGrid(DrawingContext, Rect, int, int) |
| DrawShotCenters | MethodDeclaration | L159–184 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawShotCenters(DrawingContext, Rect, int, int) |
| DrawMaskingAreas | MethodDeclaration | L186–211 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMaskingAreas(DrawingContext, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA>) |
| DrawEdgeMaskingArea | MethodDeclaration | L213–239 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawEdgeMaskingArea(DrawingContext, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA?) |
| DrawEdgeMaskingOutline | MethodDeclaration | L241–257 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawEdgeMaskingOutline(DrawingContext, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA?) |
| BuildEdgeMaskingGeometry | MethodDeclaration | L259–288 | Geometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildEdgeMaskingGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA) |
| BuildEdgeMaskingRectGeometry | MethodDeclaration | L290–310 | StreamGeometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildEdgeMaskingRectGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Rect) |
| BuildMaskingAreaGeometry | MethodDeclaration | L312–339 | StreamGeometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildMaskingAreaGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA) |
| TryProjectDoeOriginToCellMap | MethodDeclaration | L341–359 | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryProjectDoeOriginToCellMap(Point, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, out Point) |
| DrawMaskingHatches | MethodDeclaration | L361–376 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMaskingHatches(DrawingContext, Geometry, Pen, double) |
| DrawMaskedShots | MethodDeclaration | L378–418 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMaskedShots(DrawingContext, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>) |
| DrawShotMarkers | LocalFunctionStatement | L405–417 | void DrawShotMarkers(System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>, Brush, Pen) |
| DrawSelectedShot | MethodDeclaration | L420–438 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawSelectedShot(DrawingContext, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW?) |
| GetShotMapPoint | MethodDeclaration | L441–442 | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetShotMapPoint(Rect, double, double, int, int) |
| IsLandscape | MethodDeclaration | L444–447 | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.IsLandscape(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| GetCellMapRect | MethodDeclaration | L449–452 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| GetProcessedMapRect | MethodDeclaration | L454–471 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetProcessedMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect) |
| DrawExcludedTargetEdges | MethodDeclaration | L473–490 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawExcludedTargetEdges(DrawingContext, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, Rect) |
| DrawBeamPitchGrid | MethodDeclaration | L492–505 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawBeamPitchGrid(DrawingContext, double, int, double, double) |
| DrawPixelLattice | MethodDeclaration | L507–539 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawPixelLattice(DrawingContext, int, int, int, double, double) |
| DrawDoeBeams | MethodDeclaration | L541–568 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawDoeBeams(DrawingContext, double, int, double, double, System.Collections.Generic.IReadOnlyList<int>) |
| DrawLaserOffStamp | MethodDeclaration | L570–579 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawLaserOffStamp(DrawingContext, System.Collections.Generic.IReadOnlyList<int>) |
| FormatBeamList | MethodDeclaration | L581–608 | string Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.FormatBeamList(System.Collections.Generic.IReadOnlyList<int>) |
| ToDetailPoint | MethodDeclaration | L610–614 | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) |
| DrawAxes | MethodDeclaration | L616–631 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawAxes(DrawingContext, Rect) |
| DrawText | MethodDeclaration | L633–637 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawText(DrawingContext, string, Point, double, Brush) |
| DrawCenteredText | MethodDeclaration | L639–643 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawCenteredText(DrawingContext, string, Point, double, Brush) |
| CreatePen | MethodDeclaration | L645–650 | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) |
| CreateBrush | MethodDeclaration | L652–657 | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) |
| AddCircle | MethodDeclaration | L659–668 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.AddCircle(StreamGeometryContext, double, double, double) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `CellMapPortraitDesignWidth` · L9–9

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapPortraitDesignWidth |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: CellMapPortraitDesignWidth = 420.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CellMapPortraitDesignHeight` · L10–10

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapPortraitDesignHeight |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: CellMapPortraitDesignHeight = 680.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CellMapLandscapeDesignWidth` · L11–11

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapLandscapeDesignWidth |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: CellMapLandscapeDesignWidth = 680.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CellMapLandscapeDesignHeight` · L12–12

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapLandscapeDesignHeight |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: CellMapLandscapeDesignHeight = 420.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ShotDetailDesignWidth` · L13–13

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ShotDetailDesignWidth |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: ShotDetailDesignWidth = 360.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ShotDetailDesignHeight` · L14–14

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ShotDetailDesignHeight |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: ShotDetailDesignHeight = 360.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CellMapPortraitRect` · L15–15

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapPortraitRect |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(40.0, 22.0, 340.0, 612.0) |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: CellMapPortraitRect = new(40.0, 22.0, 340.0, 612.0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `CellMapLandscapeRect` · L16–16

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CellMapLandscapeRect |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(34.0, 40.0, 612.0, 340.0) |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: CellMapLandscapeRect = new(34.0, 40.0, 612.0, 340.0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `ShotDetailRect` · L17–17

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ShotDetailRect |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(42.0, 42.0, 276.0, 276.0) |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: ShotDetailRect = new(42.0, 42.0, 276.0, 276.0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetCellMapDesignWidth` · L18–21

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:18–21](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L18-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapDesignWidth(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| patternLayout | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:444–444](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L444-L444) | CRecipeCellPatternPreviewDrawing.GetCellMapDesignWidth | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L43-L43) | GetCellMapDesignWidth | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | IsLandscape | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.IsLandscape(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:444 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsLandscape(patternLayout) |
| 20 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsLandscape(patternLayout) ? CellMapLandscapeDesignWidth : CellMapPortraitDesignWidth |
| 20 | return | 호출자에게 값 또는 제어를 반환합니다: return IsLandscape(patternLayout) ? CellMapLandscapeDesignWidth : CellMapPortraitDesignWidth; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetCellMapDesignHeight` · L23–26

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:23–26](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L23-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapDesignHeight(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| patternLayout | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:453–453](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L453-L453) | CRecipeCellPatternPreviewDrawing.GetCellMapDesignHeight | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L44-L44) | GetCellMapDesignHeight | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 25 | IsLandscape | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.IsLandscape(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:444 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsLandscape(patternLayout) |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsLandscape(patternLayout) ? CellMapLandscapeDesignHeight : CellMapPortraitDesignHeight |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return IsLandscape(patternLayout) ? CellMapLandscapeDesignHeight : CellMapPortraitDesignHeight; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateCellMap` · L28–70

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:28–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L28-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateCellMap(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA>, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA?, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>, Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| maskingAreas | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA> | None | False /  |
| edgeMaskingArea | Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA? | None | False /  |
| shotGroups | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW> | None | False /  |
| selectedGroup | Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:2176–2176](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L2176-L2176) | CRecipeCellPatternPreviewDrawing.CreateCellMap | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | GetCellMapDesignWidth | resolved | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapDesignWidth(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:18 |
| 44 | GetCellMapDesignHeight | resolved | double Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapDesignHeight(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:23 |
| 45 | GetCellMapRect | resolved | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:449 |
| 46 | GetProcessedMapRect | resolved | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetProcessedMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:454 |
| 47 | new DrawingGroup | unresolved | None |
| 48 | drawing.Open | unresolved | None |
| 50 | context.PushClip | unresolved | None |
| 50 | new RectangleGeometry | unresolved | None |
| 50 | new Rect | unresolved | None |
| 51 | context.DrawRectangle | unresolved | None |
| 51 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 51 | new Rect | unresolved | None |
| 52 | context.DrawRectangle | unresolved | None |
| 52 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 53 | DrawExcludedTargetEdges | candidate | OverloadResolutionFailure |
| 54 | DrawEdgeMaskingArea | candidate | OverloadResolutionFailure |
| 55 | DrawMaskingAreas | candidate | OverloadResolutionFailure |
| 56 | DrawMapGrid | candidate | OverloadResolutionFailure |
| 57 | DrawShotCenters | candidate | OverloadResolutionFailure |
| 58 | DrawEdgeMaskingOutline | candidate | OverloadResolutionFailure |
| 59 | DrawMaskedShots | candidate | OverloadResolutionFailure |
| 60 | DrawSelectedShot | candidate | OverloadResolutionFailure |
| 61 | DrawAxes | candidate | OverloadResolutionFailure |
| 62 | context.DrawRectangle | unresolved | None |
| 62 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 63 | context.Pop | unresolved | None |
| 66 | drawing.Freeze | unresolved | None |
| 67 | new DrawingImage | unresolved | None |
| 68 | image.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 36 | local-declaration | 지역 변수를 선언합니다: var countX = cell.PatternLayout.GroupCountX; |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: countX = cell.PatternLayout.GroupCountX |
| 37 | local-declaration | 지역 변수를 선언합니다: var countY = cell.PatternLayout.GroupCountY; |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: countY = cell.PatternLayout.GroupCountY |
| 38 | if | 조건에 따라 분기합니다: if (!cell.PatternLayout.IsValid &#124;&#124; countX <= 0 &#124;&#124; countY <= 0) |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCellMapDesignWidth(cell.PatternLayout) |
| 43 | local-declaration | 지역 변수를 선언합니다: var designWidth = GetCellMapDesignWidth(cell.PatternLayout); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: designWidth = GetCellMapDesignWidth(cell.PatternLayout) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCellMapDesignHeight(cell.PatternLayout) |
| 44 | local-declaration | 지역 변수를 선언합니다: var designHeight = GetCellMapDesignHeight(cell.PatternLayout); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: designHeight = GetCellMapDesignHeight(cell.PatternLayout) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCellMapRect(cell.PatternLayout) |
| 45 | local-declaration | 지역 변수를 선언합니다: var cellMapRect = GetCellMapRect(cell.PatternLayout); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: cellMapRect = GetCellMapRect(cell.PatternLayout) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetProcessedMapRect(cell.PatternLayout, cellMapRect) |
| 46 | local-declaration | 지역 변수를 선언합니다: var processedMapRect = GetProcessedMapRect(cell.PatternLayout, cellMapRect); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: processedMapRect = GetProcessedMapRect(cell.PatternLayout, cellMapRect) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DrawingGroup() |
| 47 | local-declaration | 지역 변수를 선언합니다: var drawing = new DrawingGroup(); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: drawing = new DrawingGroup() |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.Open() |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: context = drawing.Open() |
| 48 | using | 자원 사용과 정리 범위를 지정합니다: using (var context = drawing.Open()) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(new Rect(0.0, 0.0, designWidth, designHeight))) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(new Rect(0.0, 0.0, designWidth, designHeight)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0.0, 0.0, designWidth, designHeight) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CreateBrush(1, 0, 0, 0), null, new Rect(0.0, 0.0, designWidth, designHeight)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(1, 0, 0, 0) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0.0, 0.0, designWidth, designHeight) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CreateBrush(255, 17, 24, 32), null, cellMapRect) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 17, 24, 32) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawExcludedTargetEdges(context, cell.PatternLayout, cellMapRect, processedMapRect) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawEdgeMaskingArea(context, cell, processedMapRect, edgeMaskingArea) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMaskingAreas(context, cell, processedMapRect, maskingAreas) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMapGrid(context, processedMapRect, countX, countY) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawShotCenters(context, processedMapRect, countX, countY) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawEdgeMaskingOutline(context, cell, processedMapRect, edgeMaskingArea) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMaskedShots(context, processedMapRect, cell, shotGroups) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawSelectedShot(context, processedMapRect, cell, selectedGroup) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawAxes(context, cellMapRect) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, CreatePen(255, 102, 136, 164, 1.4), cellMapRect) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 102, 136, 164, 1.4) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.Freeze() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DrawingImage(drawing) |
| 67 | local-declaration | 지역 변수를 선언합니다: var image = new DrawingImage(drawing); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: image = new DrawingImage(drawing) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: image.Freeze() |
| 69 | return | 호출자에게 값 또는 제어를 반환합니다: return image; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateCellMap"]
 N0["L38 if"]
 M -->|포함| N0
 N1["L48 using"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateShotDetail` · L72–122

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:72–122](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L72-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | ImageSource? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateShotDetail(double, int, System.Collections.Generic.IReadOnlyList<int>, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | ImageSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| centerPitchMillimeters | double | None | False /  |
| splitBeamCount | int | None | False /  |
| maskedBeamNumbers | System.Collections.Generic.IReadOnlyList<int> | None | False /  |
| isMasked | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:2177–2177](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L2177-L2177) | CRecipeCellPatternPreviewDrawing.CreateShotDetail | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 74 | CCellPatternCalculator.IsSupportedSplitBeamCount | resolved | bool Drilling.Common.Recipe.CCellPatternCalculator.IsSupportedSplitBeamCount(int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:15 |
| 80 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 87 | new DrawingGroup | unresolved | None |
| 88 | drawing.Open | unresolved | None |
| 90 | context.DrawRectangle | unresolved | None |
| 90 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 90 | new Rect | unresolved | None |
| 91 | context.DrawRectangle | unresolved | None |
| 91 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 92 | DrawBeamPitchGrid | candidate | OverloadResolutionFailure |
| 93 | ToDetailPoint | resolved | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610 |
| 94 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 97 | context.DrawLine | unresolved | None |
| 97 | new Point | unresolved | None |
| 97 | new Point | unresolved | None |
| 98 | context.DrawLine | unresolved | None |
| 98 | new Point | unresolved | None |
| 98 | new Point | unresolved | None |
| 99 | context.DrawEllipse | unresolved | None |
| 100 | DrawDoeBeams | candidate | OverloadResolutionFailure |
| 102 | DrawText | candidate | OverloadResolutionFailure |
| 105 | new Point | unresolved | None |
| 107 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 107 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 111 | DrawLaserOffStamp | candidate | OverloadResolutionFailure |
| 114 | context.DrawRectangle | unresolved | None |
| 114 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 115 | DrawAxes | candidate | OverloadResolutionFailure |
| 118 | drawing.Freeze | unresolved | None |
| 119 | new DrawingImage | unresolved | None |
| 120 | image.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(centerPitchMillimeters) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.IsSupportedSplitBeamCount(splitBeamCount) |
| 74 | if | 조건에 따라 분기합니다: if (!double.IsFinite(centerPitchMillimeters) &#124;&#124; centerPitchMillimeters <= 0.0 &#124;&#124; !CCellPatternCalculator.IsSupportedSplitBeamCount(splitBeamCount)) |
| 76 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 79 | local-declaration | 지역 변수를 선언합니다: var beamPitch = centerPitchMillimeters / splitBeamCount; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: beamPitch = centerPitchMillimeters / splitBeamCount |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(beamPitch) |
| 80 | if | 조건에 따라 분기합니다: if (!double.IsFinite(beamPitch) &#124;&#124; beamPitch <= 0.0) |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 85 | local-declaration | 지역 변수를 선언합니다: var domainMinimum = -(centerPitchMillimeters / 2.0); |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: domainMinimum = -(centerPitchMillimeters / 2.0) |
| 86 | local-declaration | 지역 변수를 선언합니다: var domainMaximum = centerPitchMillimeters / 2.0; |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: domainMaximum = centerPitchMillimeters / 2.0 |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DrawingGroup() |
| 87 | local-declaration | 지역 변수를 선언합니다: var drawing = new DrawingGroup(); |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: drawing = new DrawingGroup() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.Open() |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: context = drawing.Open() |
| 88 | using | 자원 사용과 정리 범위를 지정합니다: using (var context = drawing.Open()) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CreateBrush(1, 0, 0, 0), null, new Rect(0.0, 0.0, ShotDetailDesignWidth, ShotDetailDesignHeight)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(1, 0, 0, 0) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0.0, 0.0, ShotDetailDesignWidth, ShotDetailDesignHeight) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(CreateBrush(255, 17, 24, 32), null, ShotDetailRect) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 17, 24, 32) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawBeamPitchGrid(context, beamPitch, splitBeamCount, domainMinimum, domainMaximum) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToDetailPoint(0.0, 0.0, domainMinimum, domainMaximum) |
| 93 | local-declaration | 지역 변수를 선언합니다: var centerPoint = ToDetailPoint(0.0, 0.0, domainMinimum, domainMaximum); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: centerPoint = ToDetailPoint(0.0, 0.0, domainMinimum, domainMaximum) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 251, 191, 36, 2.0) |
| 94 | local-declaration | 지역 변수를 선언합니다: var centerPen = CreatePen(255, 251, 191, 36, 2.0); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: centerPen = CreatePen(255, 251, 191, 36, 2.0) |
| 95 | conditional-expression | 조건에 따라 결과식을 선택합니다: splitBeamCount == 1 ? 18.0 : 10.0 |
| 95 | local-declaration | 지역 변수를 선언합니다: var centerArmLength = splitBeamCount == 1 ? 18.0 : 10.0; |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: centerArmLength = splitBeamCount == 1 ? 18.0 : 10.0 |
| 96 | conditional-expression | 조건에 따라 결과식을 선택합니다: splitBeamCount == 1 ? 17.0 : 5.0 |
| 96 | local-declaration | 지역 변수를 선언합니다: var centerRingRadius = splitBeamCount == 1 ? 17.0 : 5.0; |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: centerRingRadius = splitBeamCount == 1 ? 17.0 : 5.0 |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(centerPen, new Point(centerPoint.X - centerArmLength, centerPoint.Y), new Point(centerPoint.X + centerArmLength, centerPoint.Y)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(centerPoint.X - centerArmLength, centerPoint.Y) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(centerPoint.X + centerArmLength, centerPoint.Y) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(centerPen, new Point(centerPoint.X, centerPoint.Y - centerArmLength), new Point(centerPoint.X, centerPoint.Y + centerArmLength)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(centerPoint.X, centerPoint.Y - centerArmLength) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(centerPoint.X, centerPoint.Y + centerArmLength) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawEllipse(null, centerPen, centerPoint, centerRingRadius, centerRingRadius) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawDoeBeams(context, beamPitch, splitBeamCount, domainMinimum, domainMaximum, maskedBeamNumbers) |
| 101 | local-declaration | 지역 변수를 선언합니다: var totalBeamCount = splitBeamCount * splitBeamCount; |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: totalBeamCount = splitBeamCount * splitBeamCount |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawText( context, totalBeamCount == 1 ? "DOE BEAM 01" : $"DOE BEAM 01-{totalBeamCount:00}", new Point(ShotDetailRect.Left, 14.0), 11.0, isMasked ? CreateBrush(255, 248, 113, 113) : CreateBrush(255, 74, 222, 128) ) |
| 104 | conditional-expression | 조건에 따라 결과식을 선택합니다: totalBeamCount == 1 ? "DOE BEAM 01" : $"DOE BEAM 01-{totalBeamCount:00}" |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(ShotDetailRect.Left, 14.0) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 248, 113, 113) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 74, 222, 128) |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: isMasked ? CreateBrush(255, 248, 113, 113) : CreateBrush(255, 74, 222, 128) |
| 109 | if | 조건에 따라 분기합니다: if (isMasked) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawLaserOffStamp(context, maskedBeamNumbers) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(null, CreatePen(255, 102, 136, 164, 1.4), ShotDetailRect) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 102, 136, 164, 1.4) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawAxes(context, ShotDetailRect) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.Freeze() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DrawingImage(drawing) |
| 119 | local-declaration | 지역 변수를 선언합니다: var image = new DrawingImage(drawing); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: image = new DrawingImage(drawing) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: image.Freeze() |
| 121 | return | 호출자에게 값 또는 제어를 반환합니다: return image; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateShotDetail"]
 N0["L74 if"]
 M -->|포함| N0
 N1["L80 if"]
 M -->|포함| N1
 N2["L88 using"]
 M -->|포함| N2
 N3["L109 if"]
 N2 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryResolveCellShotNo` · L124–139

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:124–139](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L124-L139)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryResolveCellShotNo(double, double, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, out int) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |
| patternLayout | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |
| cellShotNo | int | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:919–919](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L919-L919) | CRecipeCellPatternPreviewDrawing.TryResolveCellShotNo | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:930–930](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L930-L930) | CRecipeCellPatternPreviewDrawing.TryResolveCellShotNo | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 129 | GetProcessedMapRect | resolved | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetProcessedMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:454 |
| 129 | GetCellMapRect | resolved | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:449 |
| 130 | processedMapRect.Contains | unresolved | None |
| 130 | new Point | unresolved | None |
| 135 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 136 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | assignment | 값을 대상에 대입합니다: cellShotNo = 0 |
| 127 | local-declaration | 지역 변수를 선언합니다: var groupCountX = patternLayout.GroupCountX; |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: groupCountX = patternLayout.GroupCountX |
| 128 | local-declaration | 지역 변수를 선언합니다: var groupCountY = patternLayout.GroupCountY; |
| 128 | variable-initializer | 변수의 초기값을 지정합니다: groupCountY = patternLayout.GroupCountY |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetProcessedMapRect(patternLayout, GetCellMapRect(patternLayout)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetCellMapRect(patternLayout) |
| 129 | local-declaration | 지역 변수를 선언합니다: var processedMapRect = GetProcessedMapRect(patternLayout, GetCellMapRect(patternLayout)); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: processedMapRect = GetProcessedMapRect(patternLayout, GetCellMapRect(patternLayout)) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: processedMapRect.Contains(new Point(x, y)) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y) |
| 130 | if | 조건에 따라 분기합니다: if (groupCountX <= 0 &#124;&#124; groupCountY <= 0 &#124;&#124; !processedMapRect.Contains(new Point(x, y))) |
| 132 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((int)((x - processedMapRect.Left) / processedMapRect.Width * groupCountX), 0, groupCountX - 1) |
| 135 | local-declaration | 지역 변수를 선언합니다: var column = Math.Clamp((int)((x - processedMapRect.Left) / processedMapRect.Width * groupCountX), 0, groupCountX - 1); |
| 135 | variable-initializer | 변수의 초기값을 지정합니다: column = Math.Clamp((int)((x - processedMapRect.Left) / processedMapRect.Width * groupCountX), 0, groupCountX - 1) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((int)((y - processedMapRect.Top) / processedMapRect.Height * groupCountY), 0, groupCountY - 1) |
| 136 | local-declaration | 지역 변수를 선언합니다: var row = Math.Clamp((int)((y - processedMapRect.Top) / processedMapRect.Height * groupCountY), 0, groupCountY - 1); |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: row = Math.Clamp((int)((y - processedMapRect.Top) / processedMapRect.Height * groupCountY), 0, groupCountY - 1) |
| 137 | assignment | 값을 대상에 대입합니다: cellShotNo = (row * groupCountX) + column + 1 |
| 138 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryResolveCellShotNo"]
 N0["L130 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMapGrid` · L141–157

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:141–157](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L141-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMapGrid(DrawingContext, Rect, int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| mapRect | Rect | None | False /  |
| countX | int | None | False /  |
| countY | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 143 | Math.Max | resolved | int System.Math.Max(int, int) |
| 144 | Math.Max | resolved | int System.Math.Max(int, int) |
| 145 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 149 | context.DrawLine | unresolved | None |
| 149 | new Point | unresolved | None |
| 149 | new Point | unresolved | None |
| 155 | context.DrawLine | unresolved | None |
| 155 | new Point | unresolved | None |
| 155 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, countX / 6) |
| 143 | local-declaration | 지역 변수를 선언합니다: var columnStep = Math.Max(1, countX / 6); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: columnStep = Math.Max(1, countX / 6) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, countY / 8) |
| 144 | local-declaration | 지역 변수를 선언합니다: var rowStep = Math.Max(1, countY / 8); |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: rowStep = Math.Max(1, countY / 8) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(72, 102, 136, 164, 0.8) |
| 145 | local-declaration | 지역 변수를 선언합니다: var gridPen = CreatePen(72, 102, 136, 164, 0.8); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: gridPen = CreatePen(72, 102, 136, 164, 0.8) |
| 146 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: column += columnStep |
| 146 | variable-initializer | 변수의 초기값을 지정합니다: column = columnStep |
| 146 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = columnStep; column < countX; column += columnStep) |
| 148 | local-declaration | 지역 변수를 선언합니다: var x = mapRect.Left + (mapRect.Width * column / countX); |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: x = mapRect.Left + (mapRect.Width * column / countX) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(gridPen, new Point(x, mapRect.Top), new Point(x, mapRect.Bottom)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, mapRect.Top) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, mapRect.Bottom) |
| 152 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: row += rowStep |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: row = rowStep |
| 152 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = rowStep; row < countY; row += rowStep) |
| 154 | local-declaration | 지역 변수를 선언합니다: var y = mapRect.Top + (mapRect.Height * row / countY); |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: y = mapRect.Top + (mapRect.Height * row / countY) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(gridPen, new Point(mapRect.Left, y), new Point(mapRect.Right, y)) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(mapRect.Left, y) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(mapRect.Right, y) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMapGrid"]
 N0["L146 for"]
 M -->|포함| N0
 N1["L152 for"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawShotCenters` · L159–184

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:159–184](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L159-L184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawShotCenters(DrawingContext, Rect, int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| mapRect | Rect | None | False /  |
| countX | int | None | False /  |
| countY | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 163 | Math.Clamp | candidate | OverloadResolutionFailure |
| 163 | Math.Min | candidate | OverloadResolutionFailure |
| 168 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 168 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 169 | new StreamGeometry | unresolved | None |
| 170 | geometry.Open | unresolved | None |
| 176 | GetShotMapPoint | candidate | OverloadResolutionFailure |
| 177 | AddCircle | candidate | OverloadResolutionFailure |
| 182 | geometry.Freeze | unresolved | None |
| 183 | context.DrawGeometry | unresolved | None |
| 183 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 161 | local-declaration | 지역 변수를 선언합니다: var cellWidth = mapRect.Width / countX; |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: cellWidth = mapRect.Width / countX |
| 162 | local-declaration | 지역 변수를 선언합니다: var cellHeight = mapRect.Height / countY; |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: cellHeight = mapRect.Height / countY |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(Math.Min(cellWidth, cellHeight) * 0.38, 1.6, 4.2) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(cellWidth, cellHeight) |
| 163 | local-declaration | 지역 변수를 선언합니다: var pointSize = Math.Clamp(Math.Min(cellWidth, cellHeight) * 0.38, 1.6, 4.2); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: pointSize = Math.Clamp(Math.Min(cellWidth, cellHeight) * 0.38, 1.6, 4.2) |
| 164 | local-declaration | 지역 변수를 선언합니다: const int maximumPreviewPoints = 10_000; |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: maximumPreviewPoints = 10_000 |
| 165 | local-declaration | 지역 변수를 선언합니다: var total = (long)countX * countY; |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: total = (long)countX * countY |
| 166 | conditional-expression | 조건에 따라 결과식을 선택합니다: total <= maximumPreviewPoints ? 1 : (int)Math.Ceiling(Math.Sqrt(total / (double)maximumPreviewPoints)) |
| 166 | local-declaration | 지역 변수를 선언합니다: var sampleStep = total <= maximumPreviewPoints ? 1 : (int)Math.Ceiling(Math.Sqrt(total / (double)maximumPreviewPoints)); |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: sampleStep = total <= maximumPreviewPoints ? 1 : (int)Math.Ceiling(Math.Sqrt(total / (double)maximumPreviewPoints)) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(Math.Sqrt(total / (double)maximumPreviewPoints)) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(total / (double)maximumPreviewPoints) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 169 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 169 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: geometryContext = geometry.Open() |
| 170 | using | 자원 사용과 정리 범위를 지정합니다: using (var geometryContext = geometry.Open()) |
| 172 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: row += sampleStep |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: row = 0 |
| 172 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = 0; row < countY; row += sampleStep) |
| 174 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: column += sampleStep |
| 174 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 174 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < countX; column += sampleStep) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetShotMapPoint(mapRect, cellWidth, cellHeight, column + 1, row + 1) |
| 176 | local-declaration | 지역 변수를 선언합니다: var point = GetShotMapPoint(mapRect, cellWidth, cellHeight, column + 1, row + 1); |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: point = GetShotMapPoint(mapRect, cellWidth, cellHeight, column + 1, row + 1) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCircle(geometryContext, point.X, point.Y, pointSize) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(CreateBrush(235, 45, 212, 191), null, geometry) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(235, 45, 212, 191) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawShotCenters"]
 N0["L170 using"]
 M -->|포함| N0
 N1["L172 for"]
 N0 -->|포함| N1
 N2["L174 for"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMaskingAreas` · L186–211

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:186–211](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L186-L211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMaskingAreas(DrawingContext, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| mapRect | Rect | None | False /  |
| maskingAreas | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 193 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 194 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 195 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 196 | context.PushClip | unresolved | None |
| 196 | new RectangleGeometry | unresolved | None |
| 199 | BuildMaskingAreaGeometry | resolved | StreamGeometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildMaskingAreaGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:312 |
| 205 | context.DrawGeometry | unresolved | None |
| 206 | DrawMaskingHatches | candidate | OverloadResolutionFailure |
| 207 | context.DrawGeometry | unresolved | None |
| 210 | context.Pop | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 188 | if | 조건에 따라 분기합니다: if (maskingAreas.Count == 0 &#124;&#124; cell.PatternLayout.GroupCountX <= 0 &#124;&#124; cell.PatternLayout.GroupCountY <= 0 &#124;&#124; cell.PatternLayout.GroupPitchMillimeters <= 0.0) |
| 190 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(64, 248, 113, 113) |
| 193 | local-declaration | 지역 변수를 선언합니다: var fillBrush = CreateBrush(64, 248, 113, 113); |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: fillBrush = CreateBrush(64, 248, 113, 113) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(220, 248, 113, 113, 1.2) |
| 194 | local-declaration | 지역 변수를 선언합니다: var borderPen = CreatePen(220, 248, 113, 113, 1.2); |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: borderPen = CreatePen(220, 248, 113, 113, 1.2) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(120, 254, 202, 202, 0.9) |
| 195 | local-declaration | 지역 변수를 선언합니다: var hatchPen = CreatePen(120, 254, 202, 202, 0.9); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: hatchPen = CreatePen(120, 254, 202, 202, 0.9) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(mapRect)) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(mapRect) |
| 197 | foreach | 컬렉션 요소를 순회합니다: foreach (var area in maskingAreas) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildMaskingAreaGeometry(cell, mapRect, area) |
| 199 | local-declaration | 지역 변수를 선언합니다: var geometry = BuildMaskingAreaGeometry(cell, mapRect, area); |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: geometry = BuildMaskingAreaGeometry(cell, mapRect, area) |
| 200 | if | 조건에 따라 분기합니다: if (geometry is null) |
| 202 | continue | 다음 반복으로 진행합니다: continue; |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(fillBrush, null, geometry) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMaskingHatches(context, geometry, hatchPen, 7.0) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(null, borderPen, geometry) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMaskingAreas"]
 N0["L188 if"]
 M -->|포함| N0
 N1["L197 foreach"]
 M -->|포함| N1
 N2["L200 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawEdgeMaskingArea` · L213–239

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:213–239](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L213-L239)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawEdgeMaskingArea(DrawingContext, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| mapRect | Rect | None | False /  |
| edgeMaskingArea | Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 220 | BuildEdgeMaskingGeometry | resolved | Geometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildEdgeMaskingGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:259 |
| 228 | maskedGeometry.Freeze | unresolved | None |
| 231 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 232 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 233 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 234 | context.PushClip | unresolved | None |
| 234 | new RectangleGeometry | unresolved | None |
| 235 | context.DrawGeometry | unresolved | None |
| 236 | DrawMaskingHatches | candidate | OverloadResolutionFailure |
| 237 | context.DrawGeometry | unresolved | None |
| 238 | context.Pop | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 215 | if | 조건에 따라 분기합니다: if (edgeMaskingArea is null &#124;&#124; cell.PatternLayout.GroupCountX <= 0 &#124;&#124; cell.PatternLayout.GroupCountY <= 0 &#124;&#124; cell.PatternLayout.GroupPitchMillimeters <= 0.0) |
| 217 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEdgeMaskingGeometry(cell, mapRect, edgeMaskingArea) |
| 220 | local-declaration | 지역 변수를 선언합니다: var maskedGeometry = BuildEdgeMaskingGeometry(cell, mapRect, edgeMaskingArea); |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: maskedGeometry = BuildEdgeMaskingGeometry(cell, mapRect, edgeMaskingArea) |
| 221 | if | 조건에 따라 분기합니다: if (maskedGeometry is null) |
| 223 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 226 | if | 조건에 따라 분기합니다: if (maskedGeometry.CanFreeze) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskedGeometry.Freeze() |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(82, 251, 146, 60) |
| 231 | local-declaration | 지역 변수를 선언합니다: var fillBrush = CreateBrush(82, 251, 146, 60); |
| 231 | variable-initializer | 변수의 초기값을 지정합니다: fillBrush = CreateBrush(82, 251, 146, 60) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(245, 251, 146, 60, 1.4) |
| 232 | local-declaration | 지역 변수를 선언합니다: var borderPen = CreatePen(245, 251, 146, 60, 1.4); |
| 232 | variable-initializer | 변수의 초기값을 지정합니다: borderPen = CreatePen(245, 251, 146, 60, 1.4) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(165, 253, 186, 116, 0.9) |
| 233 | local-declaration | 지역 변수를 선언합니다: var hatchPen = CreatePen(165, 253, 186, 116, 0.9); |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: hatchPen = CreatePen(165, 253, 186, 116, 0.9) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(mapRect)) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(mapRect) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(fillBrush, null, maskedGeometry) |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawMaskingHatches(context, maskedGeometry, hatchPen, 8.0) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(null, borderPen, maskedGeometry) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawEdgeMaskingArea"]
 N0["L215 if"]
 M -->|포함| N0
 N1["L221 if"]
 M -->|포함| N1
 N2["L226 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawEdgeMaskingOutline` · L241–257

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:241–257](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L241-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawEdgeMaskingOutline(DrawingContext, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| mapRect | Rect | None | False /  |
| edgeMaskingArea | Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 248 | BuildEdgeMaskingGeometry | resolved | Geometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildEdgeMaskingGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:259 |
| 254 | context.PushClip | unresolved | None |
| 254 | new RectangleGeometry | unresolved | None |
| 255 | context.DrawGeometry | unresolved | None |
| 255 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 256 | context.Pop | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 243 | if | 조건에 따라 분기합니다: if (edgeMaskingArea is null) |
| 245 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEdgeMaskingGeometry(cell, mapRect, edgeMaskingArea) |
| 248 | local-declaration | 지역 변수를 선언합니다: var maskedGeometry = BuildEdgeMaskingGeometry(cell, mapRect, edgeMaskingArea); |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: maskedGeometry = BuildEdgeMaskingGeometry(cell, mapRect, edgeMaskingArea) |
| 249 | if | 조건에 따라 분기합니다: if (maskedGeometry is null) |
| 251 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(mapRect)) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(mapRect) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(null, CreatePen(255, 251, 146, 60, 1.8), maskedGeometry) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 251, 146, 60, 1.8) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawEdgeMaskingOutline"]
 N0["L243 if"]
 M -->|포함| N0
 N1["L249 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildEdgeMaskingGeometry` · L259–288

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:259–288](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L259-L288)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Geometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildEdgeMaskingGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Geometry? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| mapRect | Rect | None | False /  |
| edgeMaskingArea | Drilling.UI.Menu.Menus.ST_RECIPE_EDGE_MASKING_AREA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L220-L220) | BuildEdgeMaskingGeometry | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:248–248](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L248-L248) | BuildEdgeMaskingGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 266 | new List<Geometry> | resolved | System.Collections.Generic.List<Geometry>.List() |
| 269 | BuildEdgeMaskingRectGeometry | resolved | StreamGeometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildEdgeMaskingRectGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Rect) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:290 |
| 272 | geometries.Add | candidate | OverloadResolutionFailure |
| 284 | new CombinedGeometry | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | if | 조건에 따라 분기합니다: if (edgeMaskingArea.Bounds.Count == 0) |
| 263 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<Geometry>() |
| 266 | local-declaration | 지역 변수를 선언합니다: var geometries = new List<Geometry>(); |
| 266 | variable-initializer | 변수의 초기값을 지정합니다: geometries = new List<Geometry>() |
| 267 | foreach | 컬렉션 요소를 순회합니다: foreach (var bounds in edgeMaskingArea.Bounds) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEdgeMaskingRectGeometry(cell, mapRect, bounds) |
| 269 | local-declaration | 지역 변수를 선언합니다: var geometry = BuildEdgeMaskingRectGeometry(cell, mapRect, bounds); |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: geometry = BuildEdgeMaskingRectGeometry(cell, mapRect, bounds) |
| 270 | if | 조건에 따라 분기합니다: if (geometry is not null) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometries.Add(geometry) |
| 276 | if | 조건에 따라 분기합니다: if (geometries.Count == 0) |
| 278 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 281 | local-declaration | 지역 변수를 선언합니다: Geometry result = geometries[0]; |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: result = geometries[0] |
| 282 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 282 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < geometries.Count; index++) |
| 284 | assignment | 값을 대상에 대입합니다: result = new CombinedGeometry(GeometryCombineMode.Union, result, geometries[index]) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CombinedGeometry(GeometryCombineMode.Union, result, geometries[index]) |
| 287 | return | 호출자에게 값 또는 제어를 반환합니다: return result; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildEdgeMaskingGeometry"]
 N0["L261 if"]
 M -->|포함| N0
 N1["L267 foreach"]
 M -->|포함| N1
 N2["L270 if"]
 N1 -->|포함| N2
 N3["L276 if"]
 M -->|포함| N3
 N4["L282 for"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildEdgeMaskingRectGeometry` · L290–310

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:290–310](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L290-L310)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | StreamGeometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildEdgeMaskingRectGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Rect) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | StreamGeometry? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| mapRect | Rect | None | False /  |
| bounds | Rect | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L269-L269) | BuildEdgeMaskingRectGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 293 | TryProjectDoeOriginToCellMap | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryProjectDoeOriginToCellMap(Point, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, out Point) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:341 |
| 293 | new Point | unresolved | None |
| 294 | TryProjectDoeOriginToCellMap | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryProjectDoeOriginToCellMap(Point, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, out Point) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:341 |
| 294 | new Point | unresolved | None |
| 295 | TryProjectDoeOriginToCellMap | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryProjectDoeOriginToCellMap(Point, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, out Point) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:341 |
| 295 | new Point | unresolved | None |
| 296 | TryProjectDoeOriginToCellMap | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryProjectDoeOriginToCellMap(Point, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, out Point) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:341 |
| 296 | new Point | unresolved | None |
| 301 | new StreamGeometry | unresolved | None |
| 302 | geometry.Open | unresolved | None |
| 304 | geometryContext.BeginFigure | unresolved | None |
| 305 | geometryContext.PolyLineTo | unresolved | None |
| 308 | geometry.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 292 | if | 조건에 따라 분기합니다: if (bounds.IsEmpty &#124;&#124; !TryProjectDoeOriginToCellMap(new Point(bounds.Left, bounds.Top), cell.PatternLayout, mapRect, out var topLeft) &#124;&#124; !TryProjectDoeOriginToCellMap(new Point(bounds.Right, bounds.Top), cell.PatternLayout, …) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryProjectDoeOriginToCellMap(new Point(bounds.Left, bounds.Top), cell.PatternLayout, mapRect, out var topLeft) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left, bounds.Top) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryProjectDoeOriginToCellMap(new Point(bounds.Right, bounds.Top), cell.PatternLayout, mapRect, out var topRight) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Right, bounds.Top) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryProjectDoeOriginToCellMap(new Point(bounds.Right, bounds.Bottom), cell.PatternLayout, mapRect, out var bottomRight) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Right, bounds.Bottom) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryProjectDoeOriginToCellMap(new Point(bounds.Left, bounds.Bottom), cell.PatternLayout, mapRect, out var bottomLeft) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left, bounds.Bottom) |
| 298 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 301 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: geometryContext = geometry.Open() |
| 302 | using | 자원 사용과 정리 범위를 지정합니다: using (var geometryContext = geometry.Open()) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometryContext.BeginFigure(topLeft, true, true) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometryContext.PolyLineTo([topRight, bottomRight, bottomLeft], true, false) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 309 | return | 호출자에게 값 또는 제어를 반환합니다: return geometry; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildEdgeMaskingRectGeometry"]
 N0["L292 if"]
 M -->|포함| N0
 N1["L302 using"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildMaskingAreaGeometry` · L312–339

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:312–339](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L312-L339)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | StreamGeometry? Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.BuildMaskingAreaGeometry(Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | StreamGeometry? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| mapRect | Rect | None | False /  |
| area | Drilling.UI.Menu.Menus.ST_RECIPE_MASKING_AREA | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L199-L199) | BuildMaskingAreaGeometry | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 316 | new Point | unresolved | None |
| 317 | new Point | unresolved | None |
| 318 | new Point | unresolved | None |
| 319 | new Point | unresolved | None |
| 324 | TryProjectDoeOriginToCellMap | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryProjectDoeOriginToCellMap(Point, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, out Point) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:341 |
| 330 | new StreamGeometry | unresolved | None |
| 331 | geometry.Open | unresolved | None |
| 333 | geometryContext.BeginFigure | unresolved | None |
| 334 | geometryContext.PolyLineTo | unresolved | None |
| 334 | points.Skip(1).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 334 | points.Skip | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Skip<Point>(int) |
| 337 | geometry.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 314 | local-declaration | 지역 변수를 선언합니다: var corners = new[] { new Point(area.Bounds.Left, area.Bounds.Top), new Point(area.Bounds.Right, area.Bounds.Top), new Point(area.Bounds.Right, area.Bounds.Bottom), new Point(area.Bounds.Left, area.Bounds.Bottom) }; |
| 314 | variable-initializer | 변수의 초기값을 지정합니다: corners = new[] { new Point(area.Bounds.Left, area.Bounds.Top), new Point(area.Bounds.Right, area.Bounds.Top), new Point(area.Bounds.Right, area.Bounds.Bottom), new Point(area.Bounds.Left, area.Bounds.Bottom) } |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(area.Bounds.Left, area.Bounds.Top) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(area.Bounds.Right, area.Bounds.Top) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(area.Bounds.Right, area.Bounds.Bottom) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(area.Bounds.Left, area.Bounds.Bottom) |
| 321 | local-declaration | 지역 변수를 선언합니다: var points = new Point[corners.Length]; |
| 321 | variable-initializer | 변수의 초기값을 지정합니다: points = new Point[corners.Length] |
| 322 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 322 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < corners.Length; index++) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryProjectDoeOriginToCellMap(corners[index], cell.PatternLayout, mapRect, out points[index]) |
| 324 | if | 조건에 따라 분기합니다: if (!TryProjectDoeOriginToCellMap(corners[index], cell.PatternLayout, mapRect, out points[index])) |
| 326 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 330 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: geometryContext = geometry.Open() |
| 331 | using | 자원 사용과 정리 범위를 지정합니다: using (var geometryContext = geometry.Open()) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometryContext.BeginFigure(points[0], true, true) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometryContext.PolyLineTo(points.Skip(1).ToArray(), true, false) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(1).ToArray() |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Skip(1) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 338 | return | 호출자에게 값 또는 제어를 반환합니다: return geometry; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildMaskingAreaGeometry"]
 N0["L322 for"]
 M -->|포함| N0
 N1["L324 if"]
 N0 -->|포함| N1
 N2["L331 using"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryProjectDoeOriginToCellMap` · L341–359

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:341–359](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L341-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.TryProjectDoeOriginToCellMap(Point, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, out Point) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| localPoint | Point | None | False /  |
| patternLayout | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |
| mapRect | Rect | None | False /  |
| mapPoint | Point | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:293–293](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L293-L293) | TryProjectDoeOriginToCellMap | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L294-L294) | TryProjectDoeOriginToCellMap | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L295-L295) | TryProjectDoeOriginToCellMap | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L296-L296) | TryProjectDoeOriginToCellMap | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:324–324](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L324-L324) | TryProjectDoeOriginToCellMap | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 344 | double.IsFinite | candidate | OverloadResolutionFailure |
| 344 | double.IsFinite | candidate | OverloadResolutionFailure |
| 344 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 351 | double.IsFinite | candidate | OverloadResolutionFailure |
| 351 | double.IsFinite | candidate | OverloadResolutionFailure |
| 356 | new Point | unresolved | None |
| 357 | new Point | unresolved | None |
| 358 | double.IsFinite | candidate | OverloadResolutionFailure |
| 358 | double.IsFinite | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 343 | assignment | 값을 대상에 대입합니다: mapPoint = default |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(localPoint.X) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(localPoint.Y) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(patternLayout.GroupPitchMillimeters) |
| 344 | if | 조건에 따라 분기합니다: if (!double.IsFinite(localPoint.X) &#124;&#124; !double.IsFinite(localPoint.Y) &#124;&#124; patternLayout.GroupCountX <= 0 &#124;&#124; patternLayout.GroupCountY <= 0 &#124;&#124; !double.IsFinite(patternLayout.GroupPitchMillimeters) &#124;&#124; patternLayout.GroupPitchMil…) |
| 346 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 349 | local-declaration | 지역 변수를 선언합니다: var cellWidth = mapRect.Width / patternLayout.GroupCountX; |
| 349 | variable-initializer | 변수의 초기값을 지정합니다: cellWidth = mapRect.Width / patternLayout.GroupCountX |
| 350 | local-declaration | 지역 변수를 선언합니다: var cellHeight = mapRect.Height / patternLayout.GroupCountY; |
| 350 | variable-initializer | 변수의 초기값을 지정합니다: cellHeight = mapRect.Height / patternLayout.GroupCountY |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cellWidth) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(cellHeight) |
| 351 | if | 조건에 따라 분기합니다: if (!double.IsFinite(cellWidth) &#124;&#124; !double.IsFinite(cellHeight) &#124;&#124; cellWidth <= 0.0 &#124;&#124; cellHeight <= 0.0) |
| 353 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(mapRect.Left + (cellWidth * 0.5), mapRect.Top + (cellHeight * 0.5)) |
| 356 | local-declaration | 지역 변수를 선언합니다: var firstDoeCenter = new Point(mapRect.Left + (cellWidth * 0.5), mapRect.Top + (cellHeight * 0.5)); |
| 356 | variable-initializer | 변수의 초기값을 지정합니다: firstDoeCenter = new Point(mapRect.Left + (cellWidth * 0.5), mapRect.Top + (cellHeight * 0.5)) |
| 357 | assignment | 값을 대상에 대입합니다: mapPoint = new Point(firstDoeCenter.X + (localPoint.X / patternLayout.GroupPitchMillimeters * cellWidth), firstDoeCenter.Y + (localPoint.Y / patternLayout.GroupPitchMillimeters * cellHeight)) |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(firstDoeCenter.X + (localPoint.X / patternLayout.GroupPitchMillimeters * cellWidth), firstDoeCenter.Y + (localPoint.Y / patternLayout.GroupPitchMillimeters * cellHeight)) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(mapPoint.X) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(mapPoint.Y) |
| 358 | return | 호출자에게 값 또는 제어를 반환합니다: return double.IsFinite(mapPoint.X) && double.IsFinite(mapPoint.Y); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryProjectDoeOriginToCellMap"]
 N0["L344 if"]
 M -->|포함| N0
 N1["L351 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMaskingHatches` · L361–376

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:361–376](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L361-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMaskingHatches(DrawingContext, Geometry, Pen, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| geometry | Geometry | None | False /  |
| pen | Pen | None | False /  |
| step | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 369 | context.PushClip | unresolved | None |
| 372 | context.DrawLine | unresolved | None |
| 372 | new Point | unresolved | None |
| 372 | new Point | unresolved | None |
| 375 | context.Pop | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 363 | local-declaration | 지역 변수를 선언합니다: var bounds = geometry.Bounds; |
| 363 | variable-initializer | 변수의 초기값을 지정합니다: bounds = geometry.Bounds |
| 364 | if | 조건에 따라 분기합니다: if (bounds.IsEmpty &#124;&#124; bounds.Width <= 0.0 &#124;&#124; bounds.Height <= 0.0) |
| 366 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(geometry) |
| 370 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: offset += step |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: offset = -bounds.Height |
| 370 | for | 초기화·조건·증감이 있는 반복입니다: for (var offset = -bounds.Height; offset < bounds.Width; offset += step) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new Point(bounds.Left + offset, bounds.Bottom), new Point(bounds.Left + offset + bounds.Height, bounds.Top)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left + offset, bounds.Bottom) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(bounds.Left + offset + bounds.Height, bounds.Top) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMaskingHatches"]
 N0["L364 if"]
 M -->|포함| N0
 N1["L370 for"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawMaskedShots` · L378–418

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:378–418](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L378-L418)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawMaskedShots(DrawingContext, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| mapRect | Rect | None | False /  |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| shotGroups | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 385 | shotGroups.Where(shot => shot.IsMasked && !shot.IsChessSkipped).ToArray | resolved | Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>.ToArray<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>() |
| 385 | shotGroups.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>.Where<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW, bool>) |
| 386 | shotGroups.Where(shot => shot.IsChessSkipped).ToArray | resolved | Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>.ToArray<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>() |
| 386 | shotGroups.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>.Where<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>(System.Func<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW, bool>) |
| 394 | Math.Clamp | candidate | OverloadResolutionFailure |
| 394 | Math.Min | candidate | OverloadResolutionFailure |
| 395 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 396 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 397 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 398 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 400 | context.PushClip | unresolved | None |
| 400 | new RectangleGeometry | unresolved | None |
| 401 | DrawShotMarkers | candidate | OverloadResolutionFailure |
| 402 | DrawShotMarkers | candidate | OverloadResolutionFailure |
| 403 | context.Pop | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 380 | if | 조건에 따라 분기합니다: if (shotGroups.Count == 0) |
| 382 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shotGroups.Where(shot => shot.IsMasked && !shot.IsChessSkipped).ToArray() |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shotGroups.Where(shot => shot.IsMasked && !shot.IsChessSkipped) |
| 385 | local-declaration | 지역 변수를 선언합니다: var maskedShotGroups = shotGroups.Where(shot => shot.IsMasked && !shot.IsChessSkipped).ToArray(); |
| 385 | variable-initializer | 변수의 초기값을 지정합니다: maskedShotGroups = shotGroups.Where(shot => shot.IsMasked && !shot.IsChessSkipped).ToArray() |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shotGroups.Where(shot => shot.IsChessSkipped).ToArray() |
| 386 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: shotGroups.Where(shot => shot.IsChessSkipped) |
| 386 | local-declaration | 지역 변수를 선언합니다: var chessShotGroups = shotGroups.Where(shot => shot.IsChessSkipped).ToArray(); |
| 386 | variable-initializer | 변수의 초기값을 지정합니다: chessShotGroups = shotGroups.Where(shot => shot.IsChessSkipped).ToArray() |
| 387 | if | 조건에 따라 분기합니다: if (maskedShotGroups.Length == 0 && chessShotGroups.Length == 0) |
| 389 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 392 | local-declaration | 지역 변수를 선언합니다: var cellWidth = mapRect.Width / cell.PatternLayout.GroupCountX; |
| 392 | variable-initializer | 변수의 초기값을 지정합니다: cellWidth = mapRect.Width / cell.PatternLayout.GroupCountX |
| 393 | local-declaration | 지역 변수를 선언합니다: var cellHeight = mapRect.Height / cell.PatternLayout.GroupCountY; |
| 393 | variable-initializer | 변수의 초기값을 지정합니다: cellHeight = mapRect.Height / cell.PatternLayout.GroupCountY |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(Math.Min(cellWidth, cellHeight) * 0.58, 3.2, 7.0) |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(cellWidth, cellHeight) |
| 394 | local-declaration | 지역 변수를 선언합니다: var radius = Math.Clamp(Math.Min(cellWidth, cellHeight) * 0.58, 3.2, 7.0); |
| 394 | variable-initializer | 변수의 초기값을 지정합니다: radius = Math.Clamp(Math.Min(cellWidth, cellHeight) * 0.58, 3.2, 7.0) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(115, 248, 113, 113) |
| 395 | local-declaration | 지역 변수를 선언합니다: var maskedFillBrush = CreateBrush(115, 248, 113, 113); |
| 395 | variable-initializer | 변수의 초기값을 지정합니다: maskedFillBrush = CreateBrush(115, 248, 113, 113) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 248, 113, 113, 1.5) |
| 396 | local-declaration | 지역 변수를 선언합니다: var maskedPen = CreatePen(255, 248, 113, 113, 1.5); |
| 396 | variable-initializer | 변수의 초기값을 지정합니다: maskedPen = CreatePen(255, 248, 113, 113, 1.5) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(90, 192, 132, 252) |
| 397 | local-declaration | 지역 변수를 선언합니다: var chessFillBrush = CreateBrush(90, 192, 132, 252); |
| 397 | variable-initializer | 변수의 초기값을 지정합니다: chessFillBrush = CreateBrush(90, 192, 132, 252) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 192, 132, 252, 1.5) |
| 398 | local-declaration | 지역 변수를 선언합니다: var chessPen = CreatePen(255, 192, 132, 252, 1.5); |
| 398 | variable-initializer | 변수의 초기값을 지정합니다: chessPen = CreatePen(255, 192, 132, 252, 1.5) |
| 399 | local-declaration | 지역 변수를 선언합니다: const int maximumMaskedPreviewMarkers = 12_000; |
| 399 | variable-initializer | 변수의 초기값을 지정합니다: maximumMaskedPreviewMarkers = 12_000 |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(mapRect)) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(mapRect) |
| 401 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawShotMarkers(maskedShotGroups, maskedFillBrush, maskedPen) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawShotMarkers(chessShotGroups, chessFillBrush, chessPen) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawMaskedShots"]
 N0["L380 if"]
 M -->|포함| N0
 N1["L387 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `DrawShotMarkers` · L405–417

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:405–417](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L405-L417)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void DrawShotMarkers(System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW>, Brush, Pen) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| groups | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW> | None | False /  |
| fillBrush | Brush | None | False /  |
| pen | Pen | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 407 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 411 | GetShotMapPoint | candidate | OverloadResolutionFailure |
| 412 | context.DrawEllipse | unresolved | None |
| 413 | context.DrawLine | unresolved | None |
| 413 | new Point | unresolved | None |
| 413 | new Point | unresolved | None |
| 414 | context.DrawLine | unresolved | None |
| 414 | new Point | unresolved | None |
| 414 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(groups.Count / (double)maximumMaskedPreviewMarkers) |
| 407 | conditional-expression | 조건에 따라 결과식을 선택합니다: groups.Count <= maximumMaskedPreviewMarkers ? 1 : (int)Math.Ceiling(groups.Count / (double)maximumMaskedPreviewMarkers) |
| 407 | local-declaration | 지역 변수를 선언합니다: var sampleStep = groups.Count <= maximumMaskedPreviewMarkers ? 1 : (int)Math.Ceiling(groups.Count / (double)maximumMaskedPreviewMarkers); |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: sampleStep = groups.Count <= maximumMaskedPreviewMarkers ? 1 : (int)Math.Ceiling(groups.Count / (double)maximumMaskedPreviewMarkers) |
| 408 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: index += sampleStep |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 408 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < groups.Count; index += sampleStep) |
| 410 | local-declaration | 지역 변수를 선언합니다: var shot = groups[index]; |
| 410 | variable-initializer | 변수의 초기값을 지정합니다: shot = groups[index] |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetShotMapPoint(mapRect, cellWidth, cellHeight, shot.Column, shot.Row) |
| 411 | local-declaration | 지역 변수를 선언합니다: var point = GetShotMapPoint(mapRect, cellWidth, cellHeight, shot.Column, shot.Row); |
| 411 | variable-initializer | 변수의 초기값을 지정합니다: point = GetShotMapPoint(mapRect, cellWidth, cellHeight, shot.Column, shot.Row) |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawEllipse(fillBrush, null, point, radius * 0.58, radius * 0.58) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new Point(point.X - radius, point.Y - radius), new Point(point.X + radius, point.Y + radius)) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(point.X - radius, point.Y - radius) |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(point.X + radius, point.Y + radius) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pen, new Point(point.X - radius, point.Y + radius), new Point(point.X + radius, point.Y - radius)) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(point.X - radius, point.Y + radius) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(point.X + radius, point.Y - radius) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawShotMarkers"]
 N0["L408 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawSelectedShot` · L420–438

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:420–438](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L420-L438)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawSelectedShot(DrawingContext, Rect, Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL, Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| mapRect | Rect | None | False /  |
| cell | Drilling.UI.Menu.Menus.ST_RECIPE_CELL_VIEW_MODEL | None | False /  |
| selectedGroup | Drilling.UI.Menu.Menus.ST_SHOT_GROUP_EDITOR_ROW? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | GetShotMapPoint | candidate | OverloadResolutionFailure |
| 431 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 432 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 432 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 433 | new Pen | unresolved | None |
| 434 | markerPen.Freeze | unresolved | None |
| 435 | context.DrawEllipse | unresolved | None |
| 435 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 436 | context.DrawLine | unresolved | None |
| 436 | new Point | unresolved | None |
| 436 | new Point | unresolved | None |
| 437 | context.DrawLine | unresolved | None |
| 437 | new Point | unresolved | None |
| 437 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 422 | if | 조건에 따라 분기합니다: if (selectedGroup is null) |
| 424 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetShotMapPoint(mapRect, mapRect.Width / cell.PatternLayout.GroupCountX, mapRect.Height / cell.PatternLayout.GroupCountY, selectedGroup.Column, selectedGroup.Row) |
| 427 | local-declaration | 지역 변수를 선언합니다: var point = GetShotMapPoint(mapRect, mapRect.Width / cell.PatternLayout.GroupCountX, mapRect.Height / cell.PatternLayout.GroupCountY, selectedGroup.Column, selectedGroup.Row); |
| 427 | variable-initializer | 변수의 초기값을 지정합니다: point = GetShotMapPoint(mapRect, mapRect.Width / cell.PatternLayout.GroupCountX, mapRect.Height / cell.PatternLayout.GroupCountY, selectedGroup.Column, selectedGroup.Row) |
| 429 | assignment | 값을 대상에 대입합니다: var (x, y) = (point.X, point.Y) |
| 430 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectedGroup.IsChessSkipped ? CreateBrush(255, 192, 132, 252) : selectedGroup.IsMasked &#124;&#124; !selectedGroup.IsInsideGlass ? CreateBrush(255, 248, 113, 113) : CreateBrush(255, 251, 191, 36) |
| 430 | local-declaration | 지역 변수를 선언합니다: var markerBrush = selectedGroup.IsChessSkipped ? CreateBrush(255, 192, 132, 252) : selectedGroup.IsMasked &#124;&#124; !selectedGroup.IsInsideGlass ? CreateBrush(255, 248, 113, 113) : CreateBrush(255, 251, 191, 36); |
| 430 | variable-initializer | 변수의 초기값을 지정합니다: markerBrush = selectedGroup.IsChessSkipped ? CreateBrush(255, 192, 132, 252) : selectedGroup.IsMasked &#124;&#124; !selectedGroup.IsInsideGlass ? CreateBrush(255, 248, 113, 113) : CreateBrush(255, 251, 191, 36) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 192, 132, 252) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 248, 113, 113) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 251, 191, 36) |
| 432 | conditional-expression | 조건에 따라 결과식을 선택합니다: selectedGroup.IsMasked &#124;&#124; !selectedGroup.IsInsideGlass ? CreateBrush(255, 248, 113, 113) : CreateBrush(255, 251, 191, 36) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(markerBrush, 2.0) |
| 433 | local-declaration | 지역 변수를 선언합니다: var markerPen = new Pen(markerBrush, 2.0); |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: markerPen = new Pen(markerBrush, 2.0) |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: markerPen.Freeze() |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawEllipse(CreateBrush(150, 17, 24, 32), markerPen, point, 8.0, 8.0) |
| 435 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(150, 17, 24, 32) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(markerPen, new Point(x - 12.0, y), new Point(x + 12.0, y)) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - 12.0, y) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + 12.0, y) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(markerPen, new Point(x, y - 12.0), new Point(x, y + 12.0)) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y - 12.0) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y + 12.0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawSelectedShot"]
 N0["L422 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetShotMapPoint` · L441–442

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:441–442](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L441-L442)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetShotMapPoint(Rect, double, double, int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| mapRect | Rect | None | False /  |
| cellWidth | double | None | False /  |
| cellHeight | double | None | False /  |
| column | int | None | False /  |
| row | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 442 | new | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(mapRect.Left + ((column - 0.5) * cellWidth), mapRect.Top + ((row - 0.5) * cellHeight)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsLandscape` · L444–447

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:444–447](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L444-L447)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.IsLandscape(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| patternLayout | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L20-L20) | IsLandscape | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L25-L25) | IsLandscape | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:451–451](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L451-L451) | IsLandscape | False |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 446 | return | 호출자에게 값 또는 제어를 반환합니다: return patternLayout.PixelCountX > patternLayout.PixelCountY; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetCellMapRect` · L449–452

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:449–452](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L449-L452)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetCellMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| patternLayout | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L45-L45) | GetCellMapRect | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L129-L129) | GetCellMapRect | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 451 | IsLandscape | resolved | bool Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.IsLandscape(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:444 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsLandscape(patternLayout) |
| 451 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsLandscape(patternLayout) ? CellMapLandscapeRect : CellMapPortraitRect |
| 451 | return | 호출자에게 값 또는 제어를 반환합니다: return IsLandscape(patternLayout) ? CellMapLandscapeRect : CellMapPortraitRect; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetProcessedMapRect` · L454–471

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:454–471](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L454-L471)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.GetProcessedMapRect(Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shotGroups | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |
| cellMapRect | Rect | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L46-L46) | GetProcessedMapRect | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L129-L129) | GetProcessedMapRect | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 458 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 459 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 460 | new Rect | unresolved | None |
| 468 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 469 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 470 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 456 | if | 조건에 따라 분기합니다: if (shotGroups.PixelCountX > 0 && shotGroups.PixelCountY > 0 && shotGroups.ProcessedPixelCountX > 0 && shotGroups.ProcessedPixelCountY > 0) |
| 458 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(shotGroups.ProcessedPixelCountX / (double)shotGroups.PixelCountX, 0.0, 1.0) |
| 458 | local-declaration | 지역 변수를 선언합니다: var processedPixelRatioX = Math.Clamp(shotGroups.ProcessedPixelCountX / (double)shotGroups.PixelCountX, 0.0, 1.0); |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: processedPixelRatioX = Math.Clamp(shotGroups.ProcessedPixelCountX / (double)shotGroups.PixelCountX, 0.0, 1.0) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(shotGroups.ProcessedPixelCountY / (double)shotGroups.PixelCountY, 0.0, 1.0) |
| 459 | local-declaration | 지역 변수를 선언합니다: var processedPixelRatioY = Math.Clamp(shotGroups.ProcessedPixelCountY / (double)shotGroups.PixelCountY, 0.0, 1.0); |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: processedPixelRatioY = Math.Clamp(shotGroups.ProcessedPixelCountY / (double)shotGroups.PixelCountY, 0.0, 1.0) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(cellMapRect.Left, cellMapRect.Top, cellMapRect.Width * processedPixelRatioX, cellMapRect.Height * processedPixelRatioY) |
| 460 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(cellMapRect.Left, cellMapRect.Top, cellMapRect.Width * processedPixelRatioX, cellMapRect.Height * processedPixelRatioY); |
| 463 | if | 조건에 따라 분기합니다: if (shotGroups.TargetCountX <= 0 &#124;&#124; shotGroups.TargetCountY <= 0 &#124;&#124; shotGroups.ProcessedTargetCountX <= 0 &#124;&#124; shotGroups.ProcessedTargetCountY <= 0) |
| 465 | return | 호출자에게 값 또는 제어를 반환합니다: return cellMapRect; |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(shotGroups.ProcessedTargetCountX / (double)shotGroups.TargetCountX, 0.0, 1.0) |
| 468 | local-declaration | 지역 변수를 선언합니다: var processedRatioX = Math.Clamp(shotGroups.ProcessedTargetCountX / (double)shotGroups.TargetCountX, 0.0, 1.0); |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: processedRatioX = Math.Clamp(shotGroups.ProcessedTargetCountX / (double)shotGroups.TargetCountX, 0.0, 1.0) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(shotGroups.ProcessedTargetCountY / (double)shotGroups.TargetCountY, 0.0, 1.0) |
| 469 | local-declaration | 지역 변수를 선언합니다: var processedRatioY = Math.Clamp(shotGroups.ProcessedTargetCountY / (double)shotGroups.TargetCountY, 0.0, 1.0); |
| 469 | variable-initializer | 변수의 초기값을 지정합니다: processedRatioY = Math.Clamp(shotGroups.ProcessedTargetCountY / (double)shotGroups.TargetCountY, 0.0, 1.0) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(cellMapRect.Left, cellMapRect.Top, cellMapRect.Width * processedRatioX, cellMapRect.Height * processedRatioY) |
| 470 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(cellMapRect.Left, cellMapRect.Top, cellMapRect.Width * processedRatioX, cellMapRect.Height * processedRatioY); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetProcessedMapRect"]
 N0["L456 if"]
 M -->|포함| N0
 N1["L463 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawExcludedTargetEdges` · L473–490

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:473–490](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L473-L490)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawExcludedTargetEdges(DrawingContext, Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT, Rect, Rect) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| shotGroups | Drilling.Common.Recipe.ST_CELL_PATTERN_LAYOUT | None | False /  |
| cellMapRect | Rect | None | False /  |
| processedMapRect | Rect | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 480 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 483 | context.DrawLine | unresolved | None |
| 483 | new Point | unresolved | None |
| 483 | new Point | unresolved | None |
| 488 | context.DrawLine | unresolved | None |
| 488 | new Point | unresolved | None |
| 488 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 475 | if | 조건에 따라 분기합니다: if (!shotGroups.HasExcludedTargets) |
| 477 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(155, 100, 116, 139, 1.0) |
| 480 | local-declaration | 지역 변수를 선언합니다: var boundaryPen = CreatePen(155, 100, 116, 139, 1.0); |
| 480 | variable-initializer | 변수의 초기값을 지정합니다: boundaryPen = CreatePen(155, 100, 116, 139, 1.0) |
| 481 | if | 조건에 따라 분기합니다: if (shotGroups.ExcludedTargetCountX > 0) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(boundaryPen, new Point(processedMapRect.Right, cellMapRect.Top), new Point(processedMapRect.Right, cellMapRect.Bottom)) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(processedMapRect.Right, cellMapRect.Top) |
| 483 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(processedMapRect.Right, cellMapRect.Bottom) |
| 486 | if | 조건에 따라 분기합니다: if (shotGroups.ExcludedTargetCountY > 0) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(boundaryPen, new Point(cellMapRect.Left, processedMapRect.Bottom), new Point(cellMapRect.Right, processedMapRect.Bottom)) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(cellMapRect.Left, processedMapRect.Bottom) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(cellMapRect.Right, processedMapRect.Bottom) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawExcludedTargetEdges"]
 N0["L475 if"]
 M -->|포함| N0
 N1["L481 if"]
 M -->|포함| N1
 N2["L486 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawBeamPitchGrid` · L492–505

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:492–505](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L492-L505)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawBeamPitchGrid(DrawingContext, double, int, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| beamPitch | double | None | False /  |
| splitBeamCount | int | None | False /  |
| domainMinimum | double | None | False /  |
| domainMaximum | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 494 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 498 | ToDetailPoint | resolved | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610 |
| 499 | ToDetailPoint | resolved | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610 |
| 500 | context.DrawLine | unresolved | None |
| 501 | ToDetailPoint | resolved | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610 |
| 502 | ToDetailPoint | resolved | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610 |
| 503 | context.DrawLine | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(105, 100, 116, 139, 0.8) |
| 494 | local-declaration | 지역 변수를 선언합니다: var pitchPen = CreatePen(105, 100, 116, 139, 0.8); |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: pitchPen = CreatePen(105, 100, 116, 139, 0.8) |
| 495 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 495 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index <= splitBeamCount; index++) |
| 497 | local-declaration | 지역 변수를 선언합니다: var coordinate = domainMinimum + (index * beamPitch); |
| 497 | variable-initializer | 변수의 초기값을 지정합니다: coordinate = domainMinimum + (index * beamPitch) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToDetailPoint(coordinate, domainMinimum, domainMinimum, domainMaximum) |
| 498 | local-declaration | 지역 변수를 선언합니다: var verticalStart = ToDetailPoint(coordinate, domainMinimum, domainMinimum, domainMaximum); |
| 498 | variable-initializer | 변수의 초기값을 지정합니다: verticalStart = ToDetailPoint(coordinate, domainMinimum, domainMinimum, domainMaximum) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToDetailPoint(coordinate, domainMaximum, domainMinimum, domainMaximum) |
| 499 | local-declaration | 지역 변수를 선언합니다: var verticalEnd = ToDetailPoint(coordinate, domainMaximum, domainMinimum, domainMaximum); |
| 499 | variable-initializer | 변수의 초기값을 지정합니다: verticalEnd = ToDetailPoint(coordinate, domainMaximum, domainMinimum, domainMaximum) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pitchPen, verticalStart, verticalEnd) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToDetailPoint(domainMinimum, coordinate, domainMinimum, domainMaximum) |
| 501 | local-declaration | 지역 변수를 선언합니다: var horizontalStart = ToDetailPoint(domainMinimum, coordinate, domainMinimum, domainMaximum); |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: horizontalStart = ToDetailPoint(domainMinimum, coordinate, domainMinimum, domainMaximum) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToDetailPoint(domainMaximum, coordinate, domainMinimum, domainMaximum) |
| 502 | local-declaration | 지역 변수를 선언합니다: var horizontalEnd = ToDetailPoint(domainMaximum, coordinate, domainMinimum, domainMaximum); |
| 502 | variable-initializer | 변수의 초기값을 지정합니다: horizontalEnd = ToDetailPoint(domainMaximum, coordinate, domainMinimum, domainMaximum) |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(pitchPen, horizontalStart, horizontalEnd) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawBeamPitchGrid"]
 N0["L495 for"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawPixelLattice` · L507–539

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:507–539](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L507-L539)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawPixelLattice(DrawingContext, int, int, int, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| beamSpan | int | None | False /  |
| processPitch | int | None | False /  |
| splitBeamCount | int | None | False /  |
| domainMinimum | double | None | False /  |
| domainMaximum | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 510 | Math.Max | resolved | int System.Math.Max(int, int) |
| 510 | Math.Ceiling | resolved | double System.Math.Ceiling(double) |
| 512 | new SortedSet<int> | resolved | System.Collections.Generic.SortedSet<int>.SortedSet() |
| 515 | displayedPixelIndices.Add | resolved | bool System.Collections.Generic.SortedSet<int>.Add(int) |
| 518 | displayedPixelIndices.Add | resolved | bool System.Collections.Generic.SortedSet<int>.Add(int) |
| 521 | displayedPixelIndices.Add | resolved | bool System.Collections.Generic.SortedSet<int>.Add(int) |
| 524 | new StreamGeometry | unresolved | None |
| 525 | geometry.Open | unresolved | None |
| 531 | ToDetailPoint | resolved | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610 |
| 532 | AddCircle | candidate | OverloadResolutionFailure |
| 537 | geometry.Freeze | unresolved | None |
| 538 | context.DrawGeometry | unresolved | None |
| 538 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 509 | local-declaration | 지역 변수를 선언합니다: var pixelPointCount = beamSpan + 1; |
| 509 | variable-initializer | 변수의 초기값을 지정합니다: pixelPointCount = beamSpan + 1 |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)Math.Ceiling(pixelPointCount / 72.0)) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(pixelPointCount / 72.0) |
| 510 | local-declaration | 지역 변수를 선언합니다: var sampleStep = Math.Max(1, (int)Math.Ceiling(pixelPointCount / 72.0)); |
| 510 | variable-initializer | 변수의 초기값을 지정합니다: sampleStep = Math.Max(1, (int)Math.Ceiling(pixelPointCount / 72.0)) |
| 511 | conditional-expression | 조건에 따라 결과식을 선택합니다: pixelPointCount <= 48 ? 1.6 : 1.1 |
| 511 | local-declaration | 지역 변수를 선언합니다: var pointSize = pixelPointCount <= 48 ? 1.6 : 1.1; |
| 511 | variable-initializer | 변수의 초기값을 지정합니다: pointSize = pixelPointCount <= 48 ? 1.6 : 1.1 |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SortedSet<int>() |
| 512 | local-declaration | 지역 변수를 선언합니다: var displayedPixelIndices = new SortedSet<int>(); |
| 512 | variable-initializer | 변수의 초기값을 지정합니다: displayedPixelIndices = new SortedSet<int>() |
| 513 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: index += sampleStep |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 513 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index <= beamSpan; index += sampleStep) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayedPixelIndices.Add(index) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayedPixelIndices.Add(beamSpan) |
| 519 | variable-initializer | 변수의 초기값을 지정합니다: beamIndex = 0 |
| 519 | for | 초기화·조건·증감이 있는 반복입니다: for (var beamIndex = 0; beamIndex < splitBeamCount; beamIndex++) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: displayedPixelIndices.Add(beamIndex * processPitch) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 524 | local-declaration | 지역 변수를 선언합니다: var geometry = new StreamGeometry(); |
| 524 | variable-initializer | 변수의 초기값을 지정합니다: geometry = new StreamGeometry() |
| 525 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 525 | variable-initializer | 변수의 초기값을 지정합니다: geometryContext = geometry.Open() |
| 525 | using | 자원 사용과 정리 범위를 지정합니다: using (var geometryContext = geometry.Open()) |
| 527 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in displayedPixelIndices) |
| 529 | foreach | 컬렉션 요소를 순회합니다: foreach (var column in displayedPixelIndices) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToDetailPoint(column, row, domainMinimum, domainMaximum) |
| 531 | local-declaration | 지역 변수를 선언합니다: var point = ToDetailPoint(column, row, domainMinimum, domainMaximum); |
| 531 | variable-initializer | 변수의 초기값을 지정합니다: point = ToDetailPoint(column, row, domainMinimum, domainMaximum) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AddCircle(geometryContext, point.X, point.Y, pointSize) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(CreateBrush(190, 100, 116, 139), null, geometry) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(190, 100, 116, 139) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawPixelLattice"]
 N0["L513 for"]
 M -->|포함| N0
 N1["L519 for"]
 M -->|포함| N1
 N2["L525 using"]
 M -->|포함| N2
 N3["L527 foreach"]
 N2 -->|포함| N3
 N4["L529 foreach"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawDoeBeams` · L541–568

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:541–568](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L541-L568)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawDoeBeams(DrawingContext, double, int, double, double, System.Collections.Generic.IReadOnlyList<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| beamPitch | double | None | False /  |
| splitBeamCount | int | None | False /  |
| domainMinimum | double | None | False /  |
| domainMaximum | double | None | False /  |
| maskedBeamNumbers | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 543 | new HashSet<int> | resolved | System.Collections.Generic.HashSet<int>.HashSet() |
| 543 | maskedBeamNumbers.ToHashSet | resolved | System.Collections.Generic.HashSet<int> System.Collections.Generic.IEnumerable<int>.ToHashSet<int>() |
| 544 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 545 | new Pen | unresolved | None |
| 545 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 546 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 547 | new Pen | unresolved | None |
| 547 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 548 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 549 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 553 | beamPen.Freeze | unresolved | None |
| 554 | maskedBeamPen.Freeze | unresolved | None |
| 560 | ToDetailPoint | resolved | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610 |
| 562 | maskedBeams.Contains | resolved | bool System.Collections.Generic.HashSet<int>.Contains(int) |
| 563 | context.DrawEllipse | unresolved | None |
| 564 | context.DrawEllipse | unresolved | None |
| 565 | DrawCenteredText | candidate | OverloadResolutionFailure |
| 565 | beamNo.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 565 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<int>() |
| 543 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskedBeamNumbers.ToHashSet() |
| 543 | conditional-expression | 조건에 따라 결과식을 선택합니다: maskedBeamNumbers.Count == 0 ? new HashSet<int>() : maskedBeamNumbers.ToHashSet() |
| 543 | local-declaration | 지역 변수를 선언합니다: var maskedBeams = maskedBeamNumbers.Count == 0 ? new HashSet<int>() : maskedBeamNumbers.ToHashSet(); |
| 543 | variable-initializer | 변수의 초기값을 지정합니다: maskedBeams = maskedBeamNumbers.Count == 0 ? new HashSet<int>() : maskedBeamNumbers.ToHashSet() |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(128, 34, 197, 94) |
| 544 | local-declaration | 지역 변수를 선언합니다: var beamBrush = CreateBrush(128, 34, 197, 94); |
| 544 | variable-initializer | 변수의 초기값을 지정합니다: beamBrush = CreateBrush(128, 34, 197, 94) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CreateBrush(255, 134, 239, 172), 1.2) |
| 545 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 134, 239, 172) |
| 545 | local-declaration | 지역 변수를 선언합니다: var beamPen = new Pen(CreateBrush(255, 134, 239, 172), 1.2); |
| 545 | variable-initializer | 변수의 초기값을 지정합니다: beamPen = new Pen(CreateBrush(255, 134, 239, 172), 1.2) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(178, 248, 113, 113) |
| 546 | local-declaration | 지역 변수를 선언합니다: var maskedBeamBrush = CreateBrush(178, 248, 113, 113); |
| 546 | variable-initializer | 변수의 초기값을 지정합니다: maskedBeamBrush = CreateBrush(178, 248, 113, 113) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CreateBrush(255, 254, 202, 202), 1.7) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 254, 202, 202) |
| 547 | local-declaration | 지역 변수를 선언합니다: var maskedBeamPen = new Pen(CreateBrush(255, 254, 202, 202), 1.7); |
| 547 | variable-initializer | 변수의 초기값을 지정합니다: maskedBeamPen = new Pen(CreateBrush(255, 254, 202, 202), 1.7) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 255, 255, 255) |
| 548 | local-declaration | 지역 변수를 선언합니다: var beamTextBrush = CreateBrush(255, 255, 255, 255); |
| 548 | variable-initializer | 변수의 초기값을 지정합니다: beamTextBrush = CreateBrush(255, 255, 255, 255) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 148, 163, 184) |
| 549 | local-declaration | 지역 변수를 선언합니다: var targetPixelBrush = CreateBrush(255, 148, 163, 184); |
| 549 | variable-initializer | 변수의 초기값을 지정합니다: targetPixelBrush = CreateBrush(255, 148, 163, 184) |
| 550 | conditional-expression | 조건에 따라 결과식을 선택합니다: splitBeamCount == 1 ? 13.0 : 10.5 |
| 550 | local-declaration | 지역 변수를 선언합니다: var markerRadius = splitBeamCount == 1 ? 13.0 : 10.5; |
| 550 | variable-initializer | 변수의 초기값을 지정합니다: markerRadius = splitBeamCount == 1 ? 13.0 : 10.5 |
| 551 | conditional-expression | 조건에 따라 결과식을 선택합니다: splitBeamCount == 1 ? 9.0 : 7.5 |
| 551 | local-declaration | 지역 변수를 선언합니다: var markerFontSize = splitBeamCount == 1 ? 9.0 : 7.5; |
| 551 | variable-initializer | 변수의 초기값을 지정합니다: markerFontSize = splitBeamCount == 1 ? 9.0 : 7.5 |
| 552 | conditional-expression | 조건에 따라 결과식을 선택합니다: splitBeamCount == 1 ? -6.0 : -5.0 |
| 552 | local-declaration | 지역 변수를 선언합니다: var labelOffsetY = splitBeamCount == 1 ? -6.0 : -5.0; |
| 552 | variable-initializer | 변수의 초기값을 지정합니다: labelOffsetY = splitBeamCount == 1 ? -6.0 : -5.0 |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamPen.Freeze() |
| 554 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskedBeamPen.Freeze() |
| 555 | local-declaration | 지역 변수를 선언합니다: var centerIndex = (splitBeamCount - 1) / 2.0; |
| 555 | variable-initializer | 변수의 초기값을 지정합니다: centerIndex = (splitBeamCount - 1) / 2.0 |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: row = 0 |
| 556 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = 0; row < splitBeamCount; row++) |
| 558 | variable-initializer | 변수의 초기값을 지정합니다: column = 0 |
| 558 | for | 초기화·조건·증감이 있는 반복입니다: for (var column = 0; column < splitBeamCount; column++) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ToDetailPoint((column - centerIndex) * beamPitch, (row - centerIndex) * beamPitch, domainMinimum, domainMaximum) |
| 560 | local-declaration | 지역 변수를 선언합니다: var point = ToDetailPoint((column - centerIndex) * beamPitch, (row - centerIndex) * beamPitch, domainMinimum, domainMaximum); |
| 560 | variable-initializer | 변수의 초기값을 지정합니다: point = ToDetailPoint((column - centerIndex) * beamPitch, (row - centerIndex) * beamPitch, domainMinimum, domainMaximum) |
| 561 | local-declaration | 지역 변수를 선언합니다: var beamNo = (row * splitBeamCount) + column + 1; |
| 561 | variable-initializer | 변수의 초기값을 지정합니다: beamNo = (row * splitBeamCount) + column + 1 |
| 562 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: maskedBeams.Contains(beamNo) |
| 562 | local-declaration | 지역 변수를 선언합니다: var isMasked = maskedBeams.Contains(beamNo); |
| 562 | variable-initializer | 변수의 초기값을 지정합니다: isMasked = maskedBeams.Contains(beamNo) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawEllipse(isMasked ? maskedBeamBrush : beamBrush, isMasked ? maskedBeamPen : beamPen, point, markerRadius, markerRadius) |
| 563 | conditional-expression | 조건에 따라 결과식을 선택합니다: isMasked ? maskedBeamBrush : beamBrush |
| 563 | conditional-expression | 조건에 따라 결과식을 선택합니다: isMasked ? maskedBeamPen : beamPen |
| 564 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawEllipse(targetPixelBrush, null, point, 2.0, 2.0) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawCenteredText(context, beamNo.ToString(CultureInfo.InvariantCulture), new Point(point.X, point.Y + labelOffsetY), markerFontSize, beamTextBrush) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNo.ToString(CultureInfo.InvariantCulture) |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(point.X, point.Y + labelOffsetY) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DrawDoeBeams"]
 N0["L556 for"]
 M -->|포함| N0
 N1["L558 for"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawLaserOffStamp` · L570–579

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:570–579](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L570-L579)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawLaserOffStamp(DrawingContext, System.Collections.Generic.IReadOnlyList<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| maskedBeamNumbers | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 572 | new Rect | unresolved | None |
| 573 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 574 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 575 | context.DrawRectangle | unresolved | None |
| 576 | DrawCenteredText | candidate | OverloadResolutionFailure |
| 576 | new Point | unresolved | None |
| 576 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 577 | FormatBeamList | resolved | string Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.FormatBeamList(System.Collections.Generic.IReadOnlyList<int>) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:581 |
| 578 | DrawCenteredText | candidate | OverloadResolutionFailure |
| 578 | new Point | unresolved | None |
| 578 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(ShotDetailRect.Left + 10.0, ShotDetailRect.Bottom - 44.0, ShotDetailRect.Width - 20.0, 34.0) |
| 572 | local-declaration | 지역 변수를 선언합니다: var stampRect = new Rect(ShotDetailRect.Left + 10.0, ShotDetailRect.Bottom - 44.0, ShotDetailRect.Width - 20.0, 34.0); |
| 572 | variable-initializer | 변수의 초기값을 지정합니다: stampRect = new Rect(ShotDetailRect.Left + 10.0, ShotDetailRect.Bottom - 44.0, ShotDetailRect.Width - 20.0, 34.0) |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(205, 127, 29, 29) |
| 573 | local-declaration | 지역 변수를 선언합니다: var fillBrush = CreateBrush(205, 127, 29, 29); |
| 573 | variable-initializer | 변수의 초기값을 지정합니다: fillBrush = CreateBrush(205, 127, 29, 29) |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 248, 113, 113, 1.5) |
| 574 | local-declaration | 지역 변수를 선언합니다: var borderPen = CreatePen(255, 248, 113, 113, 1.5); |
| 574 | variable-initializer | 변수의 초기값을 지정합니다: borderPen = CreatePen(255, 248, 113, 113, 1.5) |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(fillBrush, borderPen, stampRect) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawCenteredText(context, "LASER OFF", new Point(stampRect.Left + (stampRect.Width / 2.0), stampRect.Top + 8.0), 12.0, CreateBrush(255, 255, 255, 255)) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(stampRect.Left + (stampRect.Width / 2.0), stampRect.Top + 8.0) |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 255, 255, 255) |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormatBeamList(maskedBeamNumbers) |
| 577 | conditional-expression | 조건에 따라 결과식을 선택합니다: maskedBeamNumbers.Count == 0 ? "MASKED" : $"MASKED {FormatBeamList(maskedBeamNumbers)}" |
| 577 | local-declaration | 지역 변수를 선언합니다: var beamText = maskedBeamNumbers.Count == 0 ? "MASKED" : $"MASKED {FormatBeamList(maskedBeamNumbers)}"; |
| 577 | variable-initializer | 변수의 초기값을 지정합니다: beamText = maskedBeamNumbers.Count == 0 ? "MASKED" : $"MASKED {FormatBeamList(maskedBeamNumbers)}" |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawCenteredText(context, beamText, new Point(stampRect.Left + (stampRect.Width / 2.0), stampRect.Top + 24.0), 8.0, CreateBrush(255, 254, 226, 226)) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(stampRect.Left + (stampRect.Width / 2.0), stampRect.Top + 24.0) |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 254, 226, 226) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatBeamList` · L581–608

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:581–608](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L581-L608)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.FormatBeamList(System.Collections.Generic.IReadOnlyList<int>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| beamNumbers | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:577–577](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L577-L577) | FormatBeamList | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 583 | beamNumbers.Distinct().OrderBy(number => number).ToArray | resolved | int[] System.Collections.Generic.IEnumerable<int>.ToArray<int>() |
| 583 | beamNumbers.Distinct().OrderBy | resolved | System.Linq.IOrderedEnumerable<int> System.Collections.Generic.IEnumerable<int>.OrderBy<int, int>(System.Func<int, int>) |
| 583 | beamNumbers.Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 589 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 601 | ranges.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 601 | start.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 606 | ranges.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 606 | start.ToString | resolved | string int.ToString(System.IFormatProvider?) |
| 607 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNumbers.Distinct().OrderBy(number => number).ToArray() |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNumbers.Distinct().OrderBy(number => number) |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: beamNumbers.Distinct() |
| 583 | local-declaration | 지역 변수를 선언합니다: var ordered = beamNumbers.Distinct().OrderBy(number => number).ToArray(); |
| 583 | variable-initializer | 변수의 초기값을 지정합니다: ordered = beamNumbers.Distinct().OrderBy(number => number).ToArray() |
| 584 | if | 조건에 따라 분기합니다: if (ordered.Length == 0) |
| 586 | return | 호출자에게 값 또는 제어를 반환합니다: return "BEAM"; |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 589 | local-declaration | 지역 변수를 선언합니다: var ranges = new List<string>(); |
| 589 | variable-initializer | 변수의 초기값을 지정합니다: ranges = new List<string>() |
| 590 | local-declaration | 지역 변수를 선언합니다: var start = ordered[0]; |
| 590 | variable-initializer | 변수의 초기값을 지정합니다: start = ordered[0] |
| 591 | local-declaration | 지역 변수를 선언합니다: var previous = ordered[0]; |
| 591 | variable-initializer | 변수의 초기값을 지정합니다: previous = ordered[0] |
| 592 | variable-initializer | 변수의 초기값을 지정합니다: index = 1 |
| 592 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 1; index < ordered.Length; index++) |
| 594 | local-declaration | 지역 변수를 선언합니다: var current = ordered[index]; |
| 594 | variable-initializer | 변수의 초기값을 지정합니다: current = ordered[index] |
| 595 | if | 조건에 따라 분기합니다: if (current == previous + 1) |
| 597 | assignment | 값을 대상에 대입합니다: previous = current |
| 598 | continue | 다음 반복으로 진행합니다: continue; |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ranges.Add(start == previous ? start.ToString(CultureInfo.InvariantCulture) : $"{start}-{previous}") |
| 601 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: start.ToString(CultureInfo.InvariantCulture) |
| 601 | conditional-expression | 조건에 따라 결과식을 선택합니다: start == previous ? start.ToString(CultureInfo.InvariantCulture) : $"{start}-{previous}" |
| 602 | assignment | 값을 대상에 대입합니다: start = current |
| 603 | assignment | 값을 대상에 대입합니다: previous = current |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ranges.Add(start == previous ? start.ToString(CultureInfo.InvariantCulture) : $"{start}-{previous}") |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: start.ToString(CultureInfo.InvariantCulture) |
| 606 | conditional-expression | 조건에 따라 결과식을 선택합니다: start == previous ? start.ToString(CultureInfo.InvariantCulture) : $"{start}-{previous}" |
| 607 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(",", ranges) |
| 607 | return | 호출자에게 값 또는 제어를 반환합니다: return $"BEAM {string.Join(",", ranges)}"; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FormatBeamList"]
 N0["L584 if"]
 M -->|포함| N0
 N1["L592 for"]
 M -->|포함| N1
 N2["L595 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ToDetailPoint` · L610–614

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:610–614](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L610-L614)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Point Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.ToDetailPoint(double, double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Point |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |
| domainMinimum | double | None | False /  |
| domainMaximum | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L93-L93) | ToDetailPoint | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:498–498](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L498-L498) | ToDetailPoint | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:499–499](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L499-L499) | ToDetailPoint | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:501–501](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L501-L501) | ToDetailPoint | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:502–502](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L502-L502) | ToDetailPoint | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:531–531](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L531-L531) | ToDetailPoint | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:560–560](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L560-L560) | ToDetailPoint | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 612 | Math.Max | resolved | double System.Math.Max(double, double) |
| 613 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(double.Epsilon, domainMaximum - domainMinimum) |
| 612 | local-declaration | 지역 변수를 선언합니다: var domainSize = Math.Max(double.Epsilon, domainMaximum - domainMinimum); |
| 612 | variable-initializer | 변수의 초기값을 지정합니다: domainSize = Math.Max(double.Epsilon, domainMaximum - domainMinimum) |
| 613 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(ShotDetailRect.Left + ((x - domainMinimum) / domainSize * ShotDetailRect.Width), ShotDetailRect.Top + ((y - domainMinimum) / domainSize * ShotDetailRect.Height)) |
| 613 | return | 호출자에게 값 또는 제어를 반환합니다: return new Point(ShotDetailRect.Left + ((x - domainMinimum) / domainSize * ShotDetailRect.Width), ShotDetailRect.Top + ((y - domainMinimum) / domainSize * ShotDetailRect.Height)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawAxes` · L616–631

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:616–631](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L616-L631)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawAxes(DrawingContext, Rect) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| rect | Rect | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 618 | CreatePen | resolved | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645 |
| 619 | new Point | unresolved | None |
| 620 | new Point | unresolved | None |
| 621 | new Point | unresolved | None |
| 622 | context.DrawLine | unresolved | None |
| 623 | context.DrawLine | unresolved | None |
| 623 | new Point | unresolved | None |
| 624 | context.DrawLine | unresolved | None |
| 624 | new Point | unresolved | None |
| 625 | context.DrawLine | unresolved | None |
| 626 | context.DrawLine | unresolved | None |
| 626 | new Point | unresolved | None |
| 627 | context.DrawLine | unresolved | None |
| 627 | new Point | unresolved | None |
| 628 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 629 | DrawText | candidate | OverloadResolutionFailure |
| 629 | new Point | unresolved | None |
| 630 | DrawText | candidate | OverloadResolutionFailure |
| 630 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 618 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreatePen(255, 226, 232, 240, 1.4) |
| 618 | local-declaration | 지역 변수를 선언합니다: var axisPen = CreatePen(255, 226, 232, 240, 1.4); |
| 618 | variable-initializer | 변수의 초기값을 지정합니다: axisPen = CreatePen(255, 226, 232, 240, 1.4) |
| 619 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(rect.Left, rect.Bottom + 20.0) |
| 619 | local-declaration | 지역 변수를 선언합니다: var origin = new Point(rect.Left, rect.Bottom + 20.0); |
| 619 | variable-initializer | 변수의 초기값을 지정합니다: origin = new Point(rect.Left, rect.Bottom + 20.0) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(origin.X + 42.0, origin.Y) |
| 620 | local-declaration | 지역 변수를 선언합니다: var xEnd = new Point(origin.X + 42.0, origin.Y); |
| 620 | variable-initializer | 변수의 초기값을 지정합니다: xEnd = new Point(origin.X + 42.0, origin.Y) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(origin.X, origin.Y + 18.0) |
| 621 | local-declaration | 지역 변수를 선언합니다: var yEnd = new Point(origin.X, origin.Y + 18.0); |
| 621 | variable-initializer | 변수의 초기값을 지정합니다: yEnd = new Point(origin.X, origin.Y + 18.0) |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(axisPen, origin, xEnd) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(axisPen, new Point(xEnd.X - 7.0, xEnd.Y - 4.0), xEnd) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(xEnd.X - 7.0, xEnd.Y - 4.0) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(axisPen, new Point(xEnd.X - 7.0, xEnd.Y + 4.0), xEnd) |
| 624 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(xEnd.X - 7.0, xEnd.Y + 4.0) |
| 625 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(axisPen, origin, yEnd) |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(axisPen, new Point(yEnd.X - 4.0, yEnd.Y - 7.0), yEnd) |
| 626 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(yEnd.X - 4.0, yEnd.Y - 7.0) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawLine(axisPen, new Point(yEnd.X + 4.0, yEnd.Y - 7.0), yEnd) |
| 627 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(yEnd.X + 4.0, yEnd.Y - 7.0) |
| 628 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(255, 226, 232, 240) |
| 628 | local-declaration | 지역 변수를 선언합니다: var axisBrush = CreateBrush(255, 226, 232, 240); |
| 628 | variable-initializer | 변수의 초기값을 지정합니다: axisBrush = CreateBrush(255, 226, 232, 240) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawText(context, "X+", new Point(xEnd.X + 4.0, xEnd.Y - 9.0), 11.0, axisBrush) |
| 629 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(xEnd.X + 4.0, xEnd.Y - 9.0) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DrawText(context, "Y+", new Point(yEnd.X + 5.0, yEnd.Y - 8.0), 11.0, axisBrush) |
| 630 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(yEnd.X + 5.0, yEnd.Y - 8.0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawText` · L633–637

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:633–637](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L633-L637)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawText(DrawingContext, string, Point, double, Brush) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| text | string | None | False /  |
| point | Point | None | False /  |
| fontSize | double | None | False /  |
| brush | Brush | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 635 | new FormattedText | unresolved | None |
| 635 | new Typeface | unresolved | None |
| 636 | context.DrawText | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface("Segoe UI Semibold"), fontSize, brush, 1.0) |
| 635 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Typeface("Segoe UI Semibold") |
| 635 | local-declaration | 지역 변수를 선언합니다: var formattedText = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface("Segoe UI Semibold"), fontSize, brush, 1.0); |
| 635 | variable-initializer | 변수의 초기값을 지정합니다: formattedText = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface("Segoe UI Semibold"), fontSize, brush, 1.0) |
| 636 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawText(formattedText, point) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DrawCenteredText` · L639–643

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:639–643](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L639-L643)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.DrawCenteredText(DrawingContext, string, Point, double, Brush) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | DrawingContext | None | False /  |
| text | string | None | False /  |
| center | Point | None | False /  |
| fontSize | double | None | False /  |
| brush | Brush | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 641 | new FormattedText | unresolved | None |
| 641 | new Typeface | unresolved | None |
| 642 | context.DrawText | unresolved | None |
| 642 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface("Segoe UI Semibold"), fontSize, brush, 1.0) |
| 641 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Typeface("Segoe UI Semibold") |
| 641 | local-declaration | 지역 변수를 선언합니다: var formattedText = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface("Segoe UI Semibold"), fontSize, brush, 1.0); |
| 641 | variable-initializer | 변수의 초기값을 지정합니다: formattedText = new FormattedText(text, CultureInfo.InvariantCulture, FlowDirection.LeftToRight, new Typeface("Segoe UI Semibold"), fontSize, brush, 1.0) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawText(formattedText, new Point(center.X - (formattedText.Width / 2.0), center.Y - (formattedText.Height / 2.0))) |
| 642 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(center.X - (formattedText.Width / 2.0), center.Y - (formattedText.Height / 2.0)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreatePen` · L645–650

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:645–650](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L645-L650)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Pen Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreatePen(byte, byte, byte, byte, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Pen |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| alpha | byte | None | False /  |
| red | byte | None | False /  |
| green | byte | None | False /  |
| blue | byte | None | False /  |
| thickness | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L62-L62) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L94-L94) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L114-L114) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L145-L145) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L194-L194) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L195-L195) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L232-L232) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:233–233](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L233-L233) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L255-L255) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L396-L396) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:398–398](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L398-L398) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:480–480](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L480-L480) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L494-L494) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:574–574](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L574-L574) | CreatePen | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:618–618](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L618-L618) | CreatePen | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 647 | new Pen | unresolved | None |
| 647 | CreateBrush | resolved | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652 |
| 648 | pen.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(CreateBrush(alpha, red, green, blue), thickness) |
| 647 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(alpha, red, green, blue) |
| 647 | local-declaration | 지역 변수를 선언합니다: var pen = new Pen(CreateBrush(alpha, red, green, blue), thickness); |
| 647 | variable-initializer | 변수의 초기값을 지정합니다: pen = new Pen(CreateBrush(alpha, red, green, blue), thickness) |
| 648 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pen.Freeze() |
| 649 | return | 호출자에게 값 또는 제어를 반환합니다: return pen; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateBrush` · L652–657

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:652–657](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L652-L657)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | SolidColorBrush Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.CreateBrush(byte, byte, byte, byte) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | SolidColorBrush |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| alpha | byte | None | False /  |
| red | byte | None | False /  |
| green | byte | None | False /  |
| blue | byte | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L51-L51) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L52-L52) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L90-L90) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L91-L91) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L107-L107) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L107-L107) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L183-L183) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L193-L193) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:231–231](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L231-L231) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L395-L395) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L397-L397) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:431–431](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L431-L431) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L432-L432) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L432-L432) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:435–435](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L435-L435) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:538–538](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L538-L538) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:544–544](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L544-L544) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:545–545](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L545-L545) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:546–546](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L546-L546) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:547–547](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L547-L547) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:548–548](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L548-L548) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:549–549](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L549-L549) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:573–573](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L573-L573) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:576–576](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L576-L576) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:578–578](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L578-L578) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:628–628](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L628-L628) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:647–647](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L647-L647) | CreateBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 654 | new SolidColorBrush | unresolved | None |
| 654 | Color.FromArgb | unresolved | None |
| 655 | brush.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SolidColorBrush(Color.FromArgb(alpha, red, green, blue)) |
| 654 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromArgb(alpha, red, green, blue) |
| 654 | local-declaration | 지역 변수를 선언합니다: var brush = new SolidColorBrush(Color.FromArgb(alpha, red, green, blue)); |
| 654 | variable-initializer | 변수의 초기값을 지정합니다: brush = new SolidColorBrush(Color.FromArgb(alpha, red, green, blue)) |
| 655 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: brush.Freeze() |
| 656 | return | 호출자에게 값 또는 제어를 반환합니다: return brush; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AddCircle` · L659–668

[Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:659–668](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs#L659-L668)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CRecipeCellPatternPreviewDrawing.AddCircle(StreamGeometryContext, double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs:149:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| context | StreamGeometryContext | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |
| size | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 663 | context.BeginFigure | unresolved | None |
| 663 | new Point | unresolved | None |
| 664 | context.BezierTo | unresolved | None |
| 664 | new Point | unresolved | None |
| 664 | new Point | unresolved | None |
| 664 | new Point | unresolved | None |
| 665 | context.BezierTo | unresolved | None |
| 665 | new Point | unresolved | None |
| 665 | new Point | unresolved | None |
| 665 | new Point | unresolved | None |
| 666 | context.BezierTo | unresolved | None |
| 666 | new Point | unresolved | None |
| 666 | new Point | unresolved | None |
| 666 | new Point | unresolved | None |
| 667 | context.BezierTo | unresolved | None |
| 667 | new Point | unresolved | None |
| 667 | new Point | unresolved | None |
| 667 | new Point | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 661 | local-declaration | 지역 변수를 선언합니다: var radius = size / 2.0; |
| 661 | variable-initializer | 변수의 초기값을 지정합니다: radius = size / 2.0 |
| 662 | local-declaration | 지역 변수를 선언합니다: var control = radius * 0.5522847498; |
| 662 | variable-initializer | 변수의 초기값을 지정합니다: control = radius * 0.5522847498 |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.BeginFigure(new Point(x + radius, y), true, true) |
| 663 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + radius, y) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.BezierTo(new Point(x + radius, y + control), new Point(x + control, y + radius), new Point(x, y + radius), true, false) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + radius, y + control) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + control, y + radius) |
| 664 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y + radius) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.BezierTo(new Point(x - control, y + radius), new Point(x - radius, y + control), new Point(x - radius, y), true, false) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - control, y + radius) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - radius, y + control) |
| 665 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - radius, y) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.BezierTo(new Point(x - radius, y - control), new Point(x - control, y - radius), new Point(x, y - radius), true, false) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - radius, y - control) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x - control, y - radius) |
| 666 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x, y - radius) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.BezierTo(new Point(x + control, y - radius), new Point(x + radius, y - control), new Point(x + radius, y), true, false) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + control, y - radius) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + radius, y - control) |
| 667 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(x + radius, y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CRecipeCellPatternPreviewDrawing.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
