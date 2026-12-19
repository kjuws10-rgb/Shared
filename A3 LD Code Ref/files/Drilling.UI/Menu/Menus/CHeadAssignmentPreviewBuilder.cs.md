# Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 09c6817a92690c12d560eaf0d0495c6841ca8afd74f4452aaf81c1ea9d0453c2 |
| 파일 분류 | code |
| 원본 크기/행 | 25,135 bytes / 536 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/f0fcadacf28b2282a039.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CHeadAssignmentPreviewBuilder | ClassDeclaration | 9–536 | CHeadAssignmentPreviewBuilder |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| MinimumPreviewCellAreaWidth | FieldDeclaration | L11–11 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.MinimumPreviewCellAreaWidth |
| MinimumPreviewCellAreaHeight | FieldDeclaration | L12–12 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.MinimumPreviewCellAreaHeight |
| BuildEnabledHeadNumbers | MethodDeclaration | L13–26 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| IsHeadEnabled | MethodDeclaration | L28–31 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.IsHeadEnabled(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| ReadBoolOption | MethodDeclaration | L33–46 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadBoolOption(string, bool) |
| ReadIntAny | MethodDeclaration | L48–59 | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadIntAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| ReadDoubleAny | MethodDeclaration | L61–72 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| ReadManualHeadCount | MethodDeclaration | L74–75 | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadManualHeadCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ReadScannerReferenceOffsetX | MethodDeclaration | L77–79 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadScannerReferenceOffsetX(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| BuildRecipePreview | MethodDeclaration | L81–231 | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildRecipePreview(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlySet<int>, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, bool, System.Collections.Generic.IReadOnlySet<int>?, (double X, double Y)?) |
| SelectValue | LocalFunctionStatement | L113–116 | double? SelectValue(string) |
| SelectHeadNo | LocalFunctionStatement | L139–142 | int SelectHeadNo(int) |
| SelectLong | LocalFunctionStatement | L144–147 | long SelectLong(int) |
| CreateRecipePreviewError | MethodDeclaration | L233–236 | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) |
| ResolveCellPreviewHead | MethodDeclaration | L238–260 | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ResolveCellPreviewHead(System.Collections.Generic.IReadOnlyDictionary<int, long>, System.Collections.Generic.IReadOnlyList<int>, int) |
| ShouldUseExpandedPreviewBounds | MethodDeclaration | L262–265 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ShouldUseExpandedPreviewBounds(Rect, Rect) |
| ExpandPreviewBounds | MethodDeclaration | L267–276 | Rect Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ExpandPreviewBounds(Rect, double, double, Rect) |
| ClampPreviewCoordinate | MethodDeclaration | L278–282 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ClampPreviewCoordinate(double, double, double) |
| GetPreviewHeadRange | MethodDeclaration | L284–290 | (double StartX, double EndX, double CenterX) Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.GetPreviewHeadRange(int, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, double) |
| TryProjectRecipePreviewPixel | MethodDeclaration | L292–313 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.TryProjectRecipePreviewPixel(double, double, Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, double, out double, out double, out int, out int) |
| TryBuildRecipeCellBoundary | MethodDeclaration | L315–365 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.TryBuildRecipeCellBoundary(double, double, double, int, int, double, double, double, Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, double, out StreamGeometry) |
| BuildHeadAssignmentMap | MethodDeclaration | L367–427 | Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_MAP Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildHeadAssignmentMap(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlySet<int>, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, bool) |
| GetHeadRect | LocalFunctionStatement | L376–399 | (double Left, double Top, double Width, double Height, double LabelLeft, double LabelWidth) GetHeadRect(int) |
| ReadHeadPositionX | MethodDeclaration | L429–436 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadHeadPositionX(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| ReadSettingDouble | MethodDeclaration | L438–459 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadSettingDouble(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, double, params string[]) |
| MatchesItem | LocalFunctionStatement | L442–445 | bool MatchesItem(string) |
| ReadNullableDoubleAny | MethodDeclaration | L461–464 | double? Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadNullableDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| CreateGlassFrame | MethodDeclaration | L466–490 | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateGlassFrame(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| FormatGlassSizeText | MethodDeclaration | L492–497 | string Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.FormatGlassSizeText(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| CreateHeadBrush | MethodDeclaration | L499–514 | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateHeadBrush(int, byte) |
| CreateBrush | MethodDeclaration | L516–521 | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateBrush(byte, byte, byte, byte) |
| BuildHeadLayout | MethodDeclaration | L523–535 | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildHeadLayout(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| BuildPreview | LocalFunctionStatement | L525–531 | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD BuildPreview(int) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `MinimumPreviewCellAreaWidth` · L11–11

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.MinimumPreviewCellAreaWidth |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: MinimumPreviewCellAreaWidth = 18.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `MinimumPreviewCellAreaHeight` · L12–12

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.MinimumPreviewCellAreaHeight |
| 접근/수식자 | Private / private, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: MinimumPreviewCellAreaHeight = 32.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildEnabledHeadNumbers` · L13–26

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:13–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L13-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headCount | int | None | True / 8 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L126-L126) | BuildEnabledHeadNumbers | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:374–374](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L374-L374) | BuildEnabledHeadNumbers | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6407–6407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6407-L6407) | CHeadAssignmentPreviewBuilder.BuildEnabledHeadNumbers | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8147–8147](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8147-L8147) | CHeadAssignmentPreviewBuilder.BuildEnabledHeadNumbers | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7140–7140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7140-L7140) | CHeadAssignmentPreviewBuilder.BuildEnabledHeadNumbers | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 16 | new List<int> | resolved | System.Collections.Generic.List<int>.List(int) |
| 19 | IsHeadEnabled | resolved | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.IsHeadEnabled(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:28 |
| 21 | heads.Add | resolved | void System.Collections.Generic.List<int>.Add(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(headCount, 1, 8) |
| 15 | local-declaration | 지역 변수를 선언합니다: var normalizedHeadCount = Math.Clamp(headCount, 1, 8); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: normalizedHeadCount = Math.Clamp(headCount, 1, 8) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<int>(normalizedHeadCount) |
| 16 | local-declaration | 지역 변수를 선언합니다: var heads = new List<int>(normalizedHeadCount); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: heads = new List<int>(normalizedHeadCount) |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: headNo = 1 |
| 17 | for | 초기화·조건·증감이 있는 반복입니다: for (var headNo = 1; headNo <= normalizedHeadCount; headNo++) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsHeadEnabled(parameters, headNo) |
| 19 | if | 조건에 따라 분기합니다: if (IsHeadEnabled(parameters, headNo)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: heads.Add(headNo) |
| 25 | return | 호출자에게 값 또는 제어를 반환합니다: return heads; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildEnabledHeadNumbers"]
 N0["L17 for"]
 M -->|포함| N0
 N1["L19 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsHeadEnabled` · L28–31

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:28–31](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L28-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.IsHeadEnabled(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L19-L19) | IsHeadEnabled | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 30 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 30 | ReadBoolOption | resolved | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadBoolOption(string, bool) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:33 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue($"H{headNo:00}_USE", out var value) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadBoolOption(value, true) |
| 30 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue($"H{headNo:00}_USE", out var value) ? ReadBoolOption(value, true) : true |
| 30 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters.TryGetValue($"H{headNo:00}_USE", out var value) ? ReadBoolOption(value, true) : true; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadBoolOption` · L33–46

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:33–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L33-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadBoolOption(string, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |
| defaultValue | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L30-L30) | ReadBoolOption | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 35 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 40 | value.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 40 | value.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(value) |
| 35 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(value)) |
| 37 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim().ToUpperInvariant() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Trim() |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return value.Trim().ToUpperInvariant() switch { "1" or "Y" or "YES" or "TRUE" or "ON" or "USE" => true, "0" or "N" or "NO" or "FALSE" or "OFF" or "SKIP" or "UNUSE" => false, _ => defaultValue }; |
| 40 | switch-expression | 값별 결과식을 선택합니다: value.Trim().ToUpperInvariant() switch { "1" or "Y" or "YES" or "TRUE" or "ON" or "USE" => true, "0" or "N" or "NO" or "FALSE" or "OFF" or "SKIP" or "UNUSE" => false, _ => defaultValue } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadBoolOption"]
 N0["L35 if"]
 M -->|포함| N0
 N1["L40 switch-expression"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadIntAny` · L48–59

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:48–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L48-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadIntAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | int | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L75-L75) | ReadIntAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L120-L120) | ReadIntAny | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 52 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 52 | int.TryParse | resolved | bool int.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed) |
| 52 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && int.TryParse(value, NumberStyles.Integer, CultureInfo.InvariantCulture, out var parsed)) |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return parsed; |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadIntAny"]
 N0["L50 foreach"]
 M -->|포함| N0
 N1["L52 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadDoubleAny` · L61–72

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L61-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| defaultValue | double | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L78-L78) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L79-L79) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L93-L93) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L94-L94) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L95-L95) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L96-L96) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L119-L119) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L161-L161) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L162-L162) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L163-L163) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L372-L372) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:373–373](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L373-L373) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:472–472](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L472-L472) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:473–473](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L473-L473) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:494–494](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L494-L494) | ReadDoubleAny | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:495–495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L495-L495) | ReadDoubleAny | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 65 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var parsed) |
| 65 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var parsed)) |
| 67 | return | 호출자에게 값 또는 제어를 반환합니다: return parsed; |
| 71 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadDoubleAny"]
 N0["L63 foreach"]
 M -->|포함| N0
 N1["L65 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadManualHeadCount` · L74–75

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:74–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L74-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadManualHeadCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L125-L125) | ReadManualHeadCount | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L369-L369) | ReadManualHeadCount | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7140–7140](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7140-L7140) | CHeadAssignmentPreviewBuilder.ReadManualHeadCount | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 75 | ReadIntAny | resolved | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadIntAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:48 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(ReadIntAny(parameters, 8, "HEAD_COUNT"), 1, 8) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadIntAny(parameters, 8, "HEAD_COUNT") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadScannerReferenceOffsetX` · L77–79

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:77–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L77-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadScannerReferenceOffsetX(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L122-L122) | ReadScannerReferenceOffsetX | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L370-L370) | ReadScannerReferenceOffsetX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 78 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 79 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "ESC_EDGE_TO_GLASS_EDGE", "ESC_EDGE_TO_GLASS_EDGE_X") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_CENTER_TO_SCANNER_CENTER", "GLASS_CENTER_TO_SCANNER_CENTER_X") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildRecipePreview` · L81–231

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:81–231](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L81-L231)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildRecipePreview(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlySet<int>, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, bool, System.Collections.Generic.IReadOnlySet<int>?, (double X, double Y)?) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| selectedHeadNos | System.Collections.Generic.IReadOnlySet<int> | None | False /  |
| headLayout | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT | None | False /  |
| showKeys | bool | None | True / true |
| visibleCellNos | System.Collections.Generic.IReadOnlySet<int>? | None | True / null |
| manualShift | (double X, double Y)? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6439–6439](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6439-L6439) | CHeadAssignmentPreviewBuilder.BuildRecipePreview | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6930–6930](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6930-L6930) | CHeadAssignmentPreviewBuilder.BuildRecipePreview | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8562–8562](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8562-L8562) | CHeadAssignmentPreviewBuilder.BuildRecipePreview | False |
| [Drilling.UI/Menu/Menus/CMenuMain.cs:725–725](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMain.cs#L725-L725) | CHeadAssignmentPreviewBuilder.BuildRecipePreview | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7166–7166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7166-L7166) | CHeadAssignmentPreviewBuilder.BuildRecipePreview | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:4767–4767](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L4767-L4767) | CHeadAssignmentPreviewBuilder.BuildRecipePreview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | CreateGlassFrame | resolved | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateGlassFrame(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:466 |
| 93 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 94 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 95 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 96 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 97 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 97 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 99 | CreateRecipePreviewError | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233 |
| 102 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 102 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 104 | CreateRecipePreviewError | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233 |
| 107 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 108 | CCellPatternCalculator.TryParseCellCount | resolved | bool Drilling.Common.Recipe.CCellPatternCalculator.TryParseCellCount(string?, out int, out string) · Drilling.Common/Recipe/CCellPatternCalculator.cs:30 |
| 110 | CreateRecipePreviewError | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233 |
| 118 | CCellPreviewDrawing.CreateDistortionKeyPreviews | resolved | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_DISTORTION_KEY_PREVIEW> Drilling.UI.Menu.Menus.CCellPreviewDrawing.CreateDistortionKeyPreviews(double, double, double, double, System.Func<string, double?>) · Drilling.UI/Menu/Menus/CCellPreviewDrawing.cs:61 |
| 119 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 120 | ReadIntAny | resolved | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadIntAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:48 |
| 121 | CRecipeModelPixelCountReader.ReadModelTypeCount | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadModelTypeCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CCellPatternCalculator.cs:428 |
| 122 | ReadScannerReferenceOffsetX | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadScannerReferenceOffsetX(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:77 |
| 124 | manualShift.GetValueOrDefault | resolved | (double X, double Y) (double X, double Y)?.GetValueOrDefault() |
| 125 | ReadManualHeadCount | resolved | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadManualHeadCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:74 |
| 126 | BuildEnabledHeadNumbers | resolved | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:13 |
| 127 | Enumerable.Range(1, headCount) .Select(head => GetPreviewHeadRange(head, headLayout, akMarginX)).ToArray | resolved | (double StartX, double EndX, double CenterX)[] System.Collections.Generic.IEnumerable<(double StartX, double EndX, double CenterX)>.ToArray<(double StartX, double EndX, double CenterX)>() |
| 127 | Enumerable.Range(1, headCount) .Select | resolved | System.Collections.Generic.IEnumerable<(double StartX, double EndX, double CenterX)> System.Collections.Generic.IEnumerable<int>.Select<int, (double StartX, double EndX, double CenterX)>(System.Func<int, (double StartX, double EndX, double CenterX)>) |
| 127 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 128 | GetPreviewHeadRange | resolved | (double StartX, double EndX, double CenterX) Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.GetPreviewHeadRange(int, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, double) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:284 |
| 129 | new CHeadAssignmentCache.Scope | resolved | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Scope.Scope(double, double, double, (double X, double Y)?, int) · Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:8 |
| 130 | activeHeadNos.Aggregate | resolved | int System.Collections.Generic.IEnumerable<int>.Aggregate<int, int>(int, System.Func<int, int, int>) |
| 131 | Math.Min | resolved | double System.Math.Min(double, double) |
| 132 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 134 | CreateRecipePreviewError | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233 |
| 137 | new DrawingGroup | unresolved | None |
| 138 | new Rect | unresolved | None |
| 149 | activeHeadNos.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, long> System.Collections.Generic.IEnumerable<int>.ToDictionary<int, int, long>(System.Func<int, int>, System.Func<int, long>) |
| 150 | new List<ST_CELL_PREVIEW_LABEL> | resolved | System.Collections.Generic.List<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL>.List() |
| 151 | new List<(StreamGeometry Boundary, Pen Pen)> | resolved | System.Collections.Generic.List<(StreamGeometry Boundary, Pen Pen)>.List() |
| 154 | drawing.Open | unresolved | None |
| 156 | context.DrawRectangle | unresolved | None |
| 156 | new SolidColorBrush | unresolved | None |
| 156 | Color.FromArgb | unresolved | None |
| 156 | new Rect | unresolved | None |
| 157 | context.PushClip | unresolved | None |
| 157 | new RectangleGeometry | unresolved | None |
| 160 | visibleCellNos.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<int>.Contains(int) |
| 161 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 162 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 163 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 164 | CRecipeModelPixelCountReader.ReadCellModelType | resolved | int Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadCellModelType(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:433 |
| 165 | CRecipeModelPixelCountReader.ReadPatternForModel | resolved | Drilling.Common.Recipe.ST_RECIPE_MODEL_PATTERN Drilling.Common.Recipe.CRecipeModelPixelCountReader.ReadPatternForModel(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Recipe/CCellPatternCalculator.cs:455 |
| 166 | new ST_CELL_PATTERN_DEFINITION | resolved | Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION.ST_CELL_PATTERN_DEFINITION(int, double, double, double, double, int, int, int, int, double, double) · Drilling.Common/Recipe/CCellPatternCalculator.cs:277 |
| 168 | CHeadAssignmentCache.GetCounts | resolved | Drilling.UI.Menu.Menus.CHeadAssignmentCache.Counts Drilling.UI.Menu.Menus.CHeadAssignmentCache.GetCounts(Drilling.UI.Menu.Menus.CHeadAssignmentCache.Scope, (double Start, double End, double Center)[], Drilling.Common.Recipe.ST_CELL_PATTERN_DEFINITION, System.Collections.Generic.IReadOnlyDictionary<int, long>) · Drilling.UI/Menu/Menus/CHeadAssignmentCache.cs:17 |
| 170 | CreateRecipePreviewError | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233 |
| 174 | CreateRecipePreviewError | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233 |
| 184 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 184 | TryBuildRecipeCellBoundary | resolved | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.TryBuildRecipeCellBoundary(double, double, double, int, int, double, double, double, Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, double, out StreamGeometry) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:315 |
| 186 | CreateRecipePreviewError | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233 |
| 190 | ExpandPreviewBounds | candidate | OverloadResolutionFailure |
| 191 | ShouldUseExpandedPreviewBounds | candidate | OverloadResolutionFailure |
| 192 | ResolveCellPreviewHead | resolved | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ResolveCellPreviewHead(System.Collections.Generic.IReadOnlyDictionary<int, long>, System.Collections.Generic.IReadOnlyList<int>, int) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:238 |
| 193 | selectedHeadNos.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<int>.Contains(int) |
| 195 | CreateBrush | resolved | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:516 |
| 196 | CreateHeadBrush | resolved | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateHeadBrush(int, byte) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:499 |
| 198 | CreateBrush | resolved | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateBrush(byte, byte, byte, byte) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:516 |
| 199 | CreateHeadBrush | resolved | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateHeadBrush(int, byte) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:499 |
| 200 | new Pen | unresolved | None |
| 201 | boundaryPen.Freeze | unresolved | None |
| 202 | context.DrawGeometry | unresolved | None |
| 203 | context.DrawGeometry | unresolved | None |
| 204 | drawnCellBoundaries.Add | resolved | void System.Collections.Generic.List<(StreamGeometry Boundary, Pen Pen)>.Add((StreamGeometry Boundary, Pen Pen)) |
| 207 | CCellPreviewDrawing.CreateCellLabel | resolved | Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL? Drilling.UI.Menu.Menus.CCellPreviewDrawing.CreateCellLabel(int, Rect, double, double, bool) · Drilling.UI/Menu/Menus/CCellPreviewDrawing.cs:125 |
| 210 | labels.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL>.Add(Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL) |
| 216 | context.DrawGeometry | unresolved | None |
| 219 | context.Pop | unresolved | None |
| 222 | CCellPreviewDrawing.DrawAlignKeys | candidate | OverloadResolutionFailure |
| 223 | CCellPreviewDrawing.DrawDistortionKeys | candidate | OverloadResolutionFailure |
| 227 | drawing.Freeze | unresolved | None |
| 228 | new DrawingImage | unresolved | None |
| 229 | image.Freeze | unresolved | None |
| 230 | new ST_MAIN_RECIPE_PREVIEW | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | local-declaration | 지역 변수를 선언합니다: const double canvasWidth = 860.0; |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: canvasWidth = 860.0 |
| 91 | local-declaration | 지역 변수를 선언합니다: const double canvasHeight = 520.0; |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: canvasHeight = 520.0 |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateGlassFrame(parameters) |
| 92 | local-declaration | 지역 변수를 선언합니다: var frame = CreateGlassFrame(parameters); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: frame = CreateGlassFrame(parameters) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 93 | local-declaration | 지역 변수를 선언합니다: var glassWidth = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X"); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: glassWidth = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y") |
| 94 | local-declaration | 지역 변수를 선언합니다: var glassHeight = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y"); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: glassHeight = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y") |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_X") |
| 95 | local-declaration | 지역 변수를 선언합니다: var akMarginX = ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_X"); |
| 95 | variable-initializer | 변수의 초기값을 지정합니다: akMarginX = ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_X") |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_Y") |
| 96 | local-declaration | 지역 변수를 선언합니다: var akMarginY = ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_Y"); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: akMarginY = ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_Y") |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassWidth) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassHeight) |
| 97 | if | 조건에 따라 분기합니다: if (!double.IsFinite(glassWidth) &#124;&#124; !double.IsFinite(glassHeight) &#124;&#124; glassWidth <= 0.0 &#124;&#124; glassHeight <= 0.0) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRecipePreviewError(frame, $"GLASS_SIZE_X/Y must be finite values greater than 0. " + $"Current value: {glassWidth} x {glassHeight}") |
| 99 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRecipePreviewError(frame, $"GLASS_SIZE_X/Y must be finite values greater than 0. " + $"Current value: {glassWidth} x {glassHeight}"); |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(akMarginX) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(akMarginY) |
| 102 | if | 조건에 따라 분기합니다: if (!double.IsFinite(akMarginX) &#124;&#124; !double.IsFinite(akMarginY)) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRecipePreviewError(frame, $"AK_MARGIN_X/Y must be finite values. Current value: {akMarginX} x {akMarginY}") |
| 104 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRecipePreviewError(frame, $"AK_MARGIN_X/Y must be finite values. Current value: {akMarginX} x {akMarginY}"); |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue("MAX_CELL_NUMBER", out var configuredCellCount) |
| 107 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue("MAX_CELL_NUMBER", out var configuredCellCount) ? configuredCellCount : "1" |
| 107 | local-declaration | 지역 변수를 선언합니다: var cellCountText = parameters.TryGetValue("MAX_CELL_NUMBER", out var configuredCellCount) ? configuredCellCount : "1"; |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: cellCountText = parameters.TryGetValue("MAX_CELL_NUMBER", out var configuredCellCount) ? configuredCellCount : "1" |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPatternCalculator.TryParseCellCount(cellCountText, out var cellCount, out var cellCountValidationMessage) |
| 108 | if | 조건에 따라 분기합니다: if (!CCellPatternCalculator.TryParseCellCount(cellCountText, out var cellCount, out var cellCountValidationMessage)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRecipePreviewError(frame, cellCountValidationMessage) |
| 110 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRecipePreviewError(frame, cellCountValidationMessage); |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPreviewDrawing.CreateDistortionKeyPreviews(glassWidth, glassHeight, akMarginX, akMarginY, SelectValue) |
| 118 | local-declaration | 지역 변수를 선언합니다: var distortionKeys = CCellPreviewDrawing.CreateDistortionKeyPreviews(glassWidth, glassHeight, akMarginX, akMarginY, SelectValue); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: distortionKeys = CCellPreviewDrawing.CreateDistortionKeyPreviews(glassWidth, glassHeight, akMarginX, akMarginY, SelectValue) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "PIXEL_SIZE") |
| 119 | local-declaration | 지역 변수를 선언합니다: var pixelSize = ReadDoubleAny(parameters, 0.0, "PIXEL_SIZE"); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: pixelSize = ReadDoubleAny(parameters, 0.0, "PIXEL_SIZE") |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadIntAny(parameters, 0, "SPLITED_BEAM_COUNT") |
| 120 | local-declaration | 지역 변수를 선언합니다: var splitBeamCount = ReadIntAny(parameters, 0, "SPLITED_BEAM_COUNT"); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: splitBeamCount = ReadIntAny(parameters, 0, "SPLITED_BEAM_COUNT") |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 121 | local-declaration | 지역 변수를 선언합니다: var modelTypeCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: modelTypeCount = CRecipeModelPixelCountReader.ReadModelTypeCount(parameters) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScannerReferenceOffsetX(parameters) |
| 122 | local-declaration | 지역 변수를 선언합니다: var scannerReferenceOffsetX = ReadScannerReferenceOffsetX(parameters); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: scannerReferenceOffsetX = ReadScannerReferenceOffsetX(parameters) |
| 123 | local-declaration | 지역 변수를 선언합니다: var manualMof = manualShift.HasValue; |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: manualMof = manualShift.HasValue |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manualShift.GetValueOrDefault() |
| 124 | local-declaration | 지역 변수를 선언합니다: var shift = manualShift.GetValueOrDefault(); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: shift = manualShift.GetValueOrDefault() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadManualHeadCount(parameters) |
| 125 | conditional-expression | 조건에 따라 결과식을 선택합니다: manualMof ? ReadManualHeadCount(parameters) : 8 |
| 125 | local-declaration | 지역 변수를 선언합니다: var headCount = manualMof ? ReadManualHeadCount(parameters) : 8; |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: headCount = manualMof ? ReadManualHeadCount(parameters) : 8 |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(parameters, headCount) |
| 126 | local-declaration | 지역 변수를 선언합니다: var activeHeadNos = BuildEnabledHeadNumbers(parameters, headCount); |
| 126 | variable-initializer | 변수의 초기값을 지정합니다: activeHeadNos = BuildEnabledHeadNumbers(parameters, headCount) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, headCount) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, headCount) .Select(head => GetPreviewHeadRange(head, headLayout, akMarginX)).ToArray() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, headCount) .Select(head => GetPreviewHeadRange(head, headLayout, akMarginX)) |
| 127 | local-declaration | 지역 변수를 선언합니다: var fields = Enumerable.Range(1, headCount) .Select(head => GetPreviewHeadRange(head, headLayout, akMarginX)).ToArray(); |
| 127 | variable-initializer | 변수의 초기값을 지정합니다: fields = Enumerable.Range(1, headCount) .Select(head => GetPreviewHeadRange(head, headLayout, akMarginX)).ToArray() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPreviewHeadRange(head, headLayout, akMarginX) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CHeadAssignmentCache.Scope(glassWidth, glassHeight, scannerReferenceOffsetX, manualShift, activeHeadNos.Aggregate(0, (mask, head) => mask &#124; 1 << head)) |
| 129 | local-declaration | 지역 변수를 선언합니다: var scope = new CHeadAssignmentCache.Scope(glassWidth, glassHeight, scannerReferenceOffsetX, manualShift, activeHeadNos.Aggregate(0, (mask, head) => mask &#124; 1 << head)); |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: scope = new CHeadAssignmentCache.Scope(glassWidth, glassHeight, scannerReferenceOffsetX, manualShift, activeHeadNos.Aggregate(0, (mask, head) => mask &#124; 1 << head)) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeadNos.Aggregate(0, (mask, head) => mask &#124; 1 << head) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(frame.Width / glassWidth, frame.Height / glassHeight) |
| 131 | local-declaration | 지역 변수를 선언합니다: var scale = Math.Min(frame.Width / glassWidth, frame.Height / glassHeight); |
| 131 | variable-initializer | 변수의 초기값을 지정합니다: scale = Math.Min(frame.Width / glassWidth, frame.Height / glassHeight) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(scale) |
| 132 | if | 조건에 따라 분기합니다: if (!double.IsFinite(scale) &#124;&#124; scale <= 0.0) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRecipePreviewError(frame, $"Preview scale must be a finite value greater than 0. Current value: {scale}") |
| 134 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRecipePreviewError(frame, $"Preview scale must be a finite value greater than 0. Current value: {scale}"); |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DrawingGroup() |
| 137 | local-declaration | 지역 변수를 선언합니다: var drawing = new DrawingGroup(); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: drawing = new DrawingGroup() |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(frame.CanvasLeft, frame.CanvasTop, frame.Width, frame.Height) |
| 138 | local-declaration | 지역 변수를 선언합니다: var frameBounds = new Rect(frame.CanvasLeft, frame.CanvasTop, frame.Width, frame.Height); |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: frameBounds = new Rect(frame.CanvasLeft, frame.CanvasTop, frame.Width, frame.Height) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeHeadNos.ToDictionary(SelectHeadNo, SelectLong) |
| 149 | local-declaration | 지역 변수를 선언합니다: var headPointCounts = activeHeadNos.ToDictionary(SelectHeadNo, SelectLong); |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: headPointCounts = activeHeadNos.ToDictionary(SelectHeadNo, SelectLong) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_CELL_PREVIEW_LABEL>() |
| 150 | local-declaration | 지역 변수를 선언합니다: var labels = new List<ST_CELL_PREVIEW_LABEL>(); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: labels = new List<ST_CELL_PREVIEW_LABEL>() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(StreamGeometry Boundary, Pen Pen)>() |
| 151 | local-declaration | 지역 변수를 선언합니다: var drawnCellBoundaries = new List<(StreamGeometry Boundary, Pen Pen)>(); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: drawnCellBoundaries = new List<(StreamGeometry Boundary, Pen Pen)>() |
| 152 | local-declaration | 지역 변수를 선언합니다: long unassignedPointCount = 0; |
| 152 | variable-initializer | 변수의 초기값을 지정합니다: unassignedPointCount = 0 |
| 153 | local-declaration | 지역 변수를 선언합니다: long totalShotGroups = 0; |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: totalShotGroups = 0 |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.Open() |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: context = drawing.Open() |
| 154 | using | 자원 사용과 정리 범위를 지정합니다: using (var context = drawing.Open()) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawRectangle(new SolidColorBrush(Color.FromArgb(1, 0, 0, 0)), null, new Rect(0, 0, canvasWidth, canvasHeight)) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SolidColorBrush(Color.FromArgb(1, 0, 0, 0)) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromArgb(1, 0, 0, 0) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, canvasWidth, canvasHeight) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PushClip(new RectangleGeometry(frameBounds)) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RectangleGeometry(frameBounds) |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: cellNo = 1 |
| 158 | for | 초기화·조건·증감이 있는 반복입니다: for (var cellNo = 1; cellNo <= cellCount; cellNo++) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visibleCellNos.Contains(cellNo) |
| 160 | continue | 다음 반복으로 진행합니다: continue; |
| 160 | if | 조건에 따라 분기합니다: if (visibleCellNos is not null && !visibleCellNos.Contains(cellNo)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X") |
| 161 | local-declaration | 지역 변수를 선언합니다: var firstX = ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X"); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: firstX = ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_X") |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y") |
| 162 | local-declaration | 지역 변수를 선언합니다: var firstY = ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y"); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: firstY = ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ALIGN_TO_1ST_PIXEL_Y") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ROTATION") |
| 163 | local-declaration | 지역 변수를 선언합니다: var rotation = ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ROTATION"); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: rotation = ReadDoubleAny(parameters, 0.0, $"CELL{cellNo}_ROTATION") |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadCellModelType(parameters, cellNo, modelTypeCount) |
| 164 | local-declaration | 지역 변수를 선언합니다: var modelType = CRecipeModelPixelCountReader.ReadCellModelType(parameters, cellNo, modelTypeCount); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: modelType = CRecipeModelPixelCountReader.ReadCellModelType(parameters, cellNo, modelTypeCount) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType) |
| 165 | local-declaration | 지역 변수를 선언합니다: var modelPattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: modelPattern = CRecipeModelPixelCountReader.ReadPatternForModel(parameters, modelType) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_CELL_PATTERN_DEFINITION(cellNo, firstX, firstY, rotation, pixelSize, modelPattern.PixelCountX, modelPattern.PixelCountY, modelPattern.ProcessPitch, splitBeamCount, akMarginX, akMarginY) |
| 166 | local-declaration | 지역 변수를 선언합니다: var definition = new ST_CELL_PATTERN_DEFINITION(cellNo, firstX, firstY, rotation, pixelSize, modelPattern.PixelCountX, modelPattern.PixelCountY, modelPattern.ProcessPitch, splitBeamCount, akMarginX, akMarginY); |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: definition = new ST_CELL_PATTERN_DEFINITION(cellNo, firstX, firstY, rotation, pixelSize, modelPattern.PixelCountX, modelPattern.PixelCountY, modelPattern.ProcessPitch, splitBeamCount, akMarginX, akMarginY) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CHeadAssignmentCache.GetCounts(scope, fields, definition, headPointCounts) |
| 168 | local-declaration | 지역 변수를 선언합니다: var counts = CHeadAssignmentCache.GetCounts(scope, fields, definition, headPointCounts); |
| 168 | variable-initializer | 변수의 초기값을 지정합니다: counts = CHeadAssignmentCache.GetCounts(scope, fields, definition, headPointCounts) |
| 169 | if | 조건에 따라 분기합니다: if (counts.Error is not null) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRecipePreviewError(frame, counts.Error) |
| 170 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRecipePreviewError(frame, counts.Error); |
| 172 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: totalShotGroups += counts.Total |
| 173 | if | 조건에 따라 분기합니다: if (totalShotGroups > CCellPatternCalculator.MaxTotalShotGroupCount) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRecipePreviewError(frame, $"Shot Center count {totalShotGroups:N0} exceeds the total limit {CCellPatternCalculator.MaxTotalShotGroupCount:N0}.") |
| 174 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRecipePreviewError(frame, $"Shot Center count {totalShotGroups:N0} exceeds the total limit {CCellPatternCalculator.MaxTotalShotGroupCount:N0}."); |
| 176 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: unassignedPointCount += counts.Unassigned |
| 177 | local-declaration | 지역 변수를 선언합니다: var cellHeadCounts = counts.ByHead; |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: cellHeadCounts = counts.ByHead |
| 178 | foreach | 컬렉션 요소를 순회합니다: foreach (var head in activeHeadNos) |
| 179 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: headPointCounts[head] += cellHeadCounts[head] |
| 181 | local-declaration | 지역 변수를 선언합니다: var boundaryPadding = pixelSize / 2.0; |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: boundaryPadding = pixelSize / 2.0 |
| 182 | local-declaration | 지역 변수를 선언합니다: var cellX = akMarginX + firstX + shift.X; |
| 182 | variable-initializer | 변수의 초기값을 지정합니다: cellX = akMarginX + firstX + shift.X |
| 183 | local-declaration | 지역 변수를 선언합니다: var cellY = akMarginY + firstY - shift.Y; |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: cellY = akMarginY + firstY - shift.Y |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(boundaryPadding) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryBuildRecipeCellBoundary(cellX, cellY, rotation, modelPattern.PixelCountX, modelPattern.PixelCountY, pixelSize, pixelSize, boundaryPadding, frame, scale, out var boundary) |
| 184 | if | 조건에 따라 분기합니다: if (!double.IsFinite(boundaryPadding) &#124;&#124; boundaryPadding < 0.0 &#124;&#124; !TryBuildRecipeCellBoundary(cellX, cellY, rotation, modelPattern.PixelCountX, modelPattern.PixelCountY, pixelSize, pixelSize, boundaryPadding, frame, scale, o…) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRecipePreviewError(frame, $"Cell{cellNo} boundary produces an invalid preview coordinate.") |
| 186 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRecipePreviewError(frame, $"Cell{cellNo} boundary produces an invalid preview coordinate."); |
| 189 | local-declaration | 지역 변수를 선언합니다: var boundaryBounds = boundary.Bounds; |
| 189 | variable-initializer | 변수의 초기값을 지정합니다: boundaryBounds = boundary.Bounds |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExpandPreviewBounds(boundaryBounds, MinimumPreviewCellAreaWidth, MinimumPreviewCellAreaHeight, frameBounds) |
| 190 | local-declaration | 지역 변수를 선언합니다: var displayBounds = ExpandPreviewBounds(boundaryBounds, MinimumPreviewCellAreaWidth, MinimumPreviewCellAreaHeight, frameBounds); |
| 190 | variable-initializer | 변수의 초기값을 지정합니다: displayBounds = ExpandPreviewBounds(boundaryBounds, MinimumPreviewCellAreaWidth, MinimumPreviewCellAreaHeight, frameBounds) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ShouldUseExpandedPreviewBounds(boundaryBounds, displayBounds) |
| 191 | local-declaration | 지역 변수를 선언합니다: var useDisplayBounds = ShouldUseExpandedPreviewBounds(boundaryBounds, displayBounds); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: useDisplayBounds = ShouldUseExpandedPreviewBounds(boundaryBounds, displayBounds) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveCellPreviewHead(cellHeadCounts, activeHeadNos, cellNo) |
| 192 | local-declaration | 지역 변수를 선언합니다: var cellHeadNo = ResolveCellPreviewHead(cellHeadCounts, activeHeadNos, cellNo); |
| 192 | variable-initializer | 변수의 초기값을 지정합니다: cellHeadNo = ResolveCellPreviewHead(cellHeadCounts, activeHeadNos, cellNo) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeadNos.Contains(cellHeadNo) |
| 193 | local-declaration | 지역 변수를 선언합니다: var isSelectedHead = cellHeadNo <= 0 &#124;&#124; selectedHeadNos.Count == 0 &#124;&#124; selectedHeadNos.Contains(cellHeadNo); |
| 193 | variable-initializer | 변수의 초기값을 지정합니다: isSelectedHead = cellHeadNo <= 0 &#124;&#124; selectedHeadNos.Count == 0 &#124;&#124; selectedHeadNos.Contains(cellHeadNo) |
| 194 | conditional-expression | 조건에 따라 결과식을 선택합니다: cellHeadNo <= 0 ? CreateBrush(230, 33, 33, isSelectedHead ? (byte)120 : (byte)55) : CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)145 : (byte)62) |
| 194 | local-declaration | 지역 변수를 선언합니다: var fillBrush = cellHeadNo <= 0 ? CreateBrush(230, 33, 33, isSelectedHead ? (byte)120 : (byte)55) : CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)145 : (byte)62); |
| 194 | variable-initializer | 변수의 초기값을 지정합니다: fillBrush = cellHeadNo <= 0 ? CreateBrush(230, 33, 33, isSelectedHead ? (byte)120 : (byte)55) : CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)145 : (byte)62) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(230, 33, 33, isSelectedHead ? (byte)120 : (byte)55) |
| 195 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelectedHead ? (byte)120 : (byte)55 |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)145 : (byte)62) |
| 196 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelectedHead ? (byte)145 : (byte)62 |
| 197 | conditional-expression | 조건에 따라 결과식을 선택합니다: cellHeadNo <= 0 ? CreateBrush(176, 0, 0, isSelectedHead ? (byte)240 : (byte)120) : CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)250 : (byte)135) |
| 197 | local-declaration | 지역 변수를 선언합니다: var borderBrush = cellHeadNo <= 0 ? CreateBrush(176, 0, 0, isSelectedHead ? (byte)240 : (byte)120) : CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)250 : (byte)135); |
| 197 | variable-initializer | 변수의 초기값을 지정합니다: borderBrush = cellHeadNo <= 0 ? CreateBrush(176, 0, 0, isSelectedHead ? (byte)240 : (byte)120) : CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)250 : (byte)135) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(176, 0, 0, isSelectedHead ? (byte)240 : (byte)120) |
| 198 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelectedHead ? (byte)240 : (byte)120 |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadBrush(cellHeadNo, isSelectedHead ? (byte)250 : (byte)135) |
| 199 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelectedHead ? (byte)250 : (byte)135 |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Pen(borderBrush, isSelectedHead ? 2.0 : 1.25) |
| 200 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelectedHead ? 2.0 : 1.25 |
| 200 | local-declaration | 지역 변수를 선언합니다: var boundaryPen = new Pen(borderBrush, isSelectedHead ? 2.0 : 1.25); |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: boundaryPen = new Pen(borderBrush, isSelectedHead ? 2.0 : 1.25) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: boundaryPen.Freeze() |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(fillBrush, null, boundary) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(null, boundaryPen, boundary) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawnCellBoundaries.Add((boundary, boundaryPen)) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPreviewDrawing.CreateCellLabel(cellNo, visibleCellNos is null && useDisplayBounds ? displayBounds : boundaryBounds, canvasWidth, canvasHeight) |
| 207 | conditional-expression | 조건에 따라 결과식을 선택합니다: visibleCellNos is null && useDisplayBounds ? displayBounds : boundaryBounds |
| 207 | local-declaration | 지역 변수를 선언합니다: var label = CCellPreviewDrawing.CreateCellLabel(cellNo, visibleCellNos is null && useDisplayBounds ? displayBounds : boundaryBounds, canvasWidth, canvasHeight); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: label = CCellPreviewDrawing.CreateCellLabel(cellNo, visibleCellNos is null && useDisplayBounds ? displayBounds : boundaryBounds, canvasWidth, canvasHeight) |
| 208 | if | 조건에 따라 분기합니다: if (label is not null) |
| 210 | assignment | 값을 대상에 대입합니다: CellBounds = boundaryBounds |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: labels.Add(label with { CellBounds = boundaryBounds }) |
| 214 | foreach | 컬렉션 요소를 순회합니다: foreach (var drawnCell in drawnCellBoundaries) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.DrawGeometry(null, drawnCell.Pen, drawnCell.Boundary) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.Pop() |
| 220 | if | 조건에 따라 분기합니다: if (showKeys) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPreviewDrawing.DrawAlignKeys(context, frame, glassWidth, glassHeight, akMarginX, akMarginY) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CCellPreviewDrawing.DrawDistortionKeys(context, frame, glassWidth, glassHeight, distortionKeys) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: drawing.Freeze() |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DrawingImage(drawing) |
| 228 | local-declaration | 지역 변수를 선언합니다: var image = new DrawingImage(drawing); |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: image = new DrawingImage(drawing) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: image.Freeze() |
| 230 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MAIN_RECIPE_PREVIEW(image, frame, headPointCounts, totalShotGroups, unassignedPointCount, labels) |
| 230 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MAIN_RECIPE_PREVIEW(image, frame, headPointCounts, totalShotGroups, unassignedPointCount, labels); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildRecipePreview"]
 N0["L97 if"]
 M -->|포함| N0
 N1["L102 if"]
 M -->|포함| N1
 N2["L108 if"]
 M -->|포함| N2
 N3["L132 if"]
 M -->|포함| N3
 N4["L154 using"]
 M -->|포함| N4
 N5["L158 for"]
 N4 -->|포함| N5
 N6["L160 if"]
 N5 -->|포함| N6
 N7["L169 if"]
 N5 -->|포함| N7
 N8["L173 if"]
 N5 -->|포함| N8
 N9["L178 foreach"]
 N5 -->|포함| N9
 N10["L184 if"]
 N5 -->|포함| N10
 N11["L208 if"]
 N5 -->|포함| N11
 N12["L214 foreach"]
 N4 -->|포함| N12
 N13["L220 if"]
 N4 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectValue` · L113–116

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:113–116](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L113-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? SelectValue(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | ReadNullableDoubleAny | resolved | double? Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadNullableDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:461 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadNullableDoubleAny(parameters, key) |
| 115 | return | 호출자에게 값 또는 제어를 반환합니다: return ReadNullableDoubleAny(parameters, key); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectHeadNo` · L139–142

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:139–142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L139-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int SelectHeadNo(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 141 | return | 호출자에게 값 또는 제어를 반환합니다: return headNo; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `SelectLong` · L144–147

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:144–147](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L144-L147)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long SelectLong(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| arg0 | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 146 | return | 호출자에게 값 또는 제어를 반환합니다: return 0L; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateRecipePreviewError` · L233–236

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:233–236](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L233-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateRecipePreviewError(Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| frame | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME | None | False /  |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L99-L99) | CreateRecipePreviewError | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L104-L104) | CreateRecipePreviewError | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L110-L110) | CreateRecipePreviewError | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:134–134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L134-L134) | CreateRecipePreviewError | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L170-L170) | CreateRecipePreviewError | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L174-L174) | CreateRecipePreviewError | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L186-L186) | CreateRecipePreviewError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 235 | new ST_MAIN_RECIPE_PREVIEW | resolved | Drilling.UI.Menu.Menus.ST_MAIN_RECIPE_PREVIEW.ST_MAIN_RECIPE_PREVIEW(ImageSource?, Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, System.Collections.Generic.IReadOnlyDictionary<int, long>, long, long, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_CELL_PREVIEW_LABEL>, string, int) · Drilling.UI/Menu/Menus/CMenuMain.cs:3541 |
| 235 | new Dictionary<int, long> | resolved | System.Collections.Generic.Dictionary<int, long>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MAIN_RECIPE_PREVIEW(null, frame, new Dictionary<int, long>(), 0, 0, [], $"PREVIEW ERROR / {message}") |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, long>() |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_MAIN_RECIPE_PREVIEW(null, frame, new Dictionary<int, long>(), 0, 0, [], $"PREVIEW ERROR / {message}"); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResolveCellPreviewHead` · L238–260

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:238–260](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L238-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ResolveCellPreviewHead(System.Collections.Generic.IReadOnlyDictionary<int, long>, System.Collections.Generic.IReadOnlyList<int>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cellHeadCounts | System.Collections.Generic.IReadOnlyDictionary<int, long> | None | False /  |
| activeHeadNos | System.Collections.Generic.IReadOnlyList<int> | None | False /  |
| cellNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L192-L192) | ResolveCellPreviewHead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 244 | cellHeadCounts.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<int, long>.TryGetValue(int, out long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 240 | local-declaration | 지역 변수를 선언합니다: var selectedHeadNo = 0; |
| 240 | variable-initializer | 변수의 초기값을 지정합니다: selectedHeadNo = 0 |
| 241 | local-declaration | 지역 변수를 선언합니다: var selectedCount = 0L; |
| 241 | variable-initializer | 변수의 초기값을 지정합니다: selectedCount = 0L |
| 242 | foreach | 컬렉션 요소를 순회합니다: foreach (var headNo in activeHeadNos) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cellHeadCounts.TryGetValue(headNo, out var value) |
| 244 | conditional-expression | 조건에 따라 결과식을 선택합니다: cellHeadCounts.TryGetValue(headNo, out var value) ? value : 0L |
| 244 | local-declaration | 지역 변수를 선언합니다: var count = cellHeadCounts.TryGetValue(headNo, out var value) ? value : 0L; |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: count = cellHeadCounts.TryGetValue(headNo, out var value) ? value : 0L |
| 245 | if | 조건에 따라 분기합니다: if (count <= selectedCount) |
| 247 | continue | 다음 반복으로 진행합니다: continue; |
| 250 | assignment | 값을 대상에 대입합니다: selectedHeadNo = headNo |
| 251 | assignment | 값을 대상에 대입합니다: selectedCount = count |
| 254 | if | 조건에 따라 분기합니다: if (selectedHeadNo > 0) |
| 256 | return | 호출자에게 값 또는 제어를 반환합니다: return selectedHeadNo; |
| 259 | return | 호출자에게 값 또는 제어를 반환합니다: return 0; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ResolveCellPreviewHead"]
 N0["L242 foreach"]
 M -->|포함| N0
 N1["L245 if"]
 N0 -->|포함| N1
 N2["L254 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShouldUseExpandedPreviewBounds` · L262–265

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:262–265](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L262-L265)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ShouldUseExpandedPreviewBounds(Rect, Rect) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| actualBounds | Rect | None | False /  |
| displayBounds | Rect | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 264 | Math.Abs | candidate | OverloadResolutionFailure |
| 264 | Math.Abs | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(actualBounds.Width - displayBounds.Width) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(actualBounds.Height - displayBounds.Height) |
| 264 | return | 호출자에게 값 또는 제어를 반환합니다: return !actualBounds.IsEmpty && (Math.Abs(actualBounds.Width - displayBounds.Width) > 0.001 &#124;&#124; Math.Abs(actualBounds.Height - displayBounds.Height) > 0.001); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExpandPreviewBounds` · L267–276

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:267–276](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L267-L276)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Rect Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ExpandPreviewBounds(Rect, double, double, Rect) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Rect |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| bounds | Rect | None | False /  |
| minimumWidth | double | None | False /  |
| minimumHeight | double | None | False /  |
| limitBounds | Rect | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 269 | ClampPreviewCoordinate | candidate | OverloadResolutionFailure |
| 270 | ClampPreviewCoordinate | candidate | OverloadResolutionFailure |
| 271 | Math.Max | candidate | OverloadResolutionFailure |
| 272 | Math.Max | candidate | OverloadResolutionFailure |
| 273 | Math.Min | candidate | OverloadResolutionFailure |
| 273 | Math.Max | candidate | OverloadResolutionFailure |
| 274 | Math.Min | candidate | OverloadResolutionFailure |
| 274 | Math.Max | candidate | OverloadResolutionFailure |
| 275 | new Rect | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampPreviewCoordinate(bounds.Left, limitBounds.Left, limitBounds.Right) |
| 269 | local-declaration | 지역 변수를 선언합니다: var left = ClampPreviewCoordinate(bounds.Left, limitBounds.Left, limitBounds.Right); |
| 269 | variable-initializer | 변수의 초기값을 지정합니다: left = ClampPreviewCoordinate(bounds.Left, limitBounds.Left, limitBounds.Right) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ClampPreviewCoordinate(bounds.Top, limitBounds.Top, limitBounds.Bottom) |
| 270 | local-declaration | 지역 변수를 선언합니다: var top = ClampPreviewCoordinate(bounds.Top, limitBounds.Top, limitBounds.Bottom); |
| 270 | variable-initializer | 변수의 초기값을 지정합니다: top = ClampPreviewCoordinate(bounds.Top, limitBounds.Top, limitBounds.Bottom) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1.0, limitBounds.Right - left) |
| 271 | local-declaration | 지역 변수를 선언합니다: var maximumWidth = Math.Max(1.0, limitBounds.Right - left); |
| 271 | variable-initializer | 변수의 초기값을 지정합니다: maximumWidth = Math.Max(1.0, limitBounds.Right - left) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1.0, limitBounds.Bottom - top) |
| 272 | local-declaration | 지역 변수를 선언합니다: var maximumHeight = Math.Max(1.0, limitBounds.Bottom - top); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: maximumHeight = Math.Max(1.0, limitBounds.Bottom - top) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(Math.Max(bounds.Width, minimumWidth), maximumWidth) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(bounds.Width, minimumWidth) |
| 273 | local-declaration | 지역 변수를 선언합니다: var width = Math.Min(Math.Max(bounds.Width, minimumWidth), maximumWidth); |
| 273 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Min(Math.Max(bounds.Width, minimumWidth), maximumWidth) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(Math.Max(bounds.Height, minimumHeight), maximumHeight) |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(bounds.Height, minimumHeight) |
| 274 | local-declaration | 지역 변수를 선언합니다: var height = Math.Min(Math.Max(bounds.Height, minimumHeight), maximumHeight); |
| 274 | variable-initializer | 변수의 초기값을 지정합니다: height = Math.Min(Math.Max(bounds.Height, minimumHeight), maximumHeight) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(left, top, width, height) |
| 275 | return | 호출자에게 값 또는 제어를 반환합니다: return new Rect(left, top, width, height); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ClampPreviewCoordinate` · L278–282

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:278–282](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L278-L282)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ClampPreviewCoordinate(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |
| minimum | double | None | False /  |
| maximum | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 280 | Math.Max | resolved | double System.Math.Max(double, double) |
| 281 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(minimum, maximum) |
| 280 | local-declaration | 지역 변수를 선언합니다: var safeMaximum = Math.Max(minimum, maximum); |
| 280 | variable-initializer | 변수의 초기값을 지정합니다: safeMaximum = Math.Max(minimum, maximum) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(value, minimum, safeMaximum) |
| 281 | return | 호출자에게 값 또는 제어를 반환합니다: return Math.Clamp(value, minimum, safeMaximum); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetPreviewHeadRange` · L284–290

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:284–290](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L284-L290)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double StartX, double EndX, double CenterX) Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.GetPreviewHeadRange(int, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (double StartX, double EndX, double CenterX) |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| headLayout | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT | None | False /  |
| akMarginX | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L128-L128) | GetPreviewHeadRange | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L389-L389) | GetPreviewHeadRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 286 | headLayout.GetField | resolved | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT.GetField(int) · Drilling.UI/Menu/Menus/CMenuMain.cs:3553 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: headLayout.GetField(headNo) |
| 286 | local-declaration | 지역 변수를 선언합니다: var field = headLayout.GetField(headNo); |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: field = headLayout.GetField(headNo) |
| 287 | local-declaration | 지역 변수를 선언합니다: var centerX = akMarginX + field.PositionX; |
| 287 | variable-initializer | 변수의 초기값을 지정합니다: centerX = akMarginX + field.PositionX |
| 288 | local-declaration | 지역 변수를 선언합니다: var halfWidth = field.ScanFieldWidthX / 2.0; |
| 288 | variable-initializer | 변수의 초기값을 지정합니다: halfWidth = field.ScanFieldWidthX / 2.0 |
| 289 | return | 호출자에게 값 또는 제어를 반환합니다: return (centerX - halfWidth, centerX + halfWidth, centerX); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryProjectRecipePreviewPixel` · L292–313

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:292–313](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L292-L313)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.TryProjectRecipePreviewPixel(double, double, Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, double, out double, out double, out int, out int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| designX | double | None | False /  |
| designY | double | None | False /  |
| frame | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME | None | False /  |
| scale | double | None | False /  |
| canvasX | double | Out | False /  |
| canvasY | double | Out | False /  |
| pixelX | int | Out | False /  |
| pixelY | int | Out | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 298 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 298 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 298 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 298 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 298 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 303 | Math.Round | resolved | double System.Math.Round(double) |
| 304 | Math.Round | resolved | double System.Math.Round(double) |
| 305 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 305 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 294 | assignment | 값을 대상에 대입합니다: canvasX = frame.CanvasLeft + (designX * scale) |
| 295 | assignment | 값을 대상에 대입합니다: canvasY = frame.CanvasTop + (designY * scale) |
| 296 | assignment | 값을 대상에 대입합니다: pixelX = 0 |
| 297 | assignment | 값을 대상에 대입합니다: pixelY = 0 |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(designX) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(designY) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(scale) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(canvasX) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(canvasY) |
| 298 | if | 조건에 따라 분기합니다: if (!double.IsFinite(designX) &#124;&#124; !double.IsFinite(designY) &#124;&#124; !double.IsFinite(scale) &#124;&#124; scale <= 0.0 &#124;&#124; !double.IsFinite(canvasX) &#124;&#124; !double.IsFinite(canvasY)) |
| 300 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(canvasX) |
| 303 | local-declaration | 지역 변수를 선언합니다: var roundedX = Math.Round(canvasX); |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: roundedX = Math.Round(canvasX) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Round(canvasY) |
| 304 | local-declaration | 지역 변수를 선언합니다: var roundedY = Math.Round(canvasY); |
| 304 | variable-initializer | 변수의 초기값을 지정합니다: roundedY = Math.Round(canvasY) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(roundedX) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(roundedY) |
| 305 | if | 조건에 따라 분기합니다: if (!double.IsFinite(roundedX) &#124;&#124; !double.IsFinite(roundedY) &#124;&#124; roundedX < int.MinValue &#124;&#124; roundedX > int.MaxValue &#124;&#124; roundedY < int.MinValue &#124;&#124; roundedY > int.MaxValue) |
| 307 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 310 | assignment | 값을 대상에 대입합니다: pixelX = (int)roundedX |
| 311 | assignment | 값을 대상에 대입합니다: pixelY = (int)roundedY |
| 312 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryProjectRecipePreviewPixel"]
 N0["L298 if"]
 M -->|포함| N0
 N1["L305 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryBuildRecipeCellBoundary` · L315–365

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:315–365](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L315-L365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.TryBuildRecipeCellBoundary(double, double, double, int, int, double, double, double, Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME, double, out StreamGeometry) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| firstX | double | None | False /  |
| firstY | double | None | False /  |
| rotation | double | None | False /  |
| countX | int | None | False /  |
| countY | int | None | False /  |
| pitchX | double | None | False /  |
| pitchY | double | None | False /  |
| padding | double | None | False /  |
| frame | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME | None | False /  |
| scale | double | None | False /  |
| geometry | StreamGeometry | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L184-L184) | TryBuildRecipeCellBoundary | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 330 | Math.Cos | resolved | double System.Math.Cos(double) |
| 331 | Math.Sin | resolved | double System.Math.Sin(double) |
| 336 | new Point | unresolved | None |
| 337 | new Point | unresolved | None |
| 338 | new Point | unresolved | None |
| 339 | new Point | unresolved | None |
| 347 | TryProjectRecipePreviewPixel | candidate | OverloadResolutionFailure |
| 349 | new StreamGeometry | unresolved | None |
| 353 | new Point | unresolved | None |
| 356 | new StreamGeometry | unresolved | None |
| 357 | geometry.Open | unresolved | None |
| 359 | context.BeginFigure | unresolved | None |
| 360 | context.PolyLineTo | unresolved | None |
| 360 | corners.Skip(1).ToArray | resolved | Point[] System.Collections.Generic.IEnumerable<Point>.ToArray<Point>() |
| 360 | corners.Skip | resolved | System.Collections.Generic.IEnumerable<Point> System.Collections.Generic.IEnumerable<Point>.Skip<Point>(int) |
| 363 | geometry.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 329 | local-declaration | 지역 변수를 선언합니다: var radians = rotation * Math.PI / 180.0; |
| 329 | variable-initializer | 변수의 초기값을 지정합니다: radians = rotation * Math.PI / 180.0 |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(radians) |
| 330 | local-declaration | 지역 변수를 선언합니다: var cos = Math.Cos(radians); |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: cos = Math.Cos(radians) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(radians) |
| 331 | local-declaration | 지역 변수를 선언합니다: var sin = Math.Sin(radians); |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: sin = Math.Sin(radians) |
| 332 | local-declaration | 지역 변수를 선언합니다: var maxX = ((countX - 1) * pitchX) + padding; |
| 332 | variable-initializer | 변수의 초기값을 지정합니다: maxX = ((countX - 1) * pitchX) + padding |
| 333 | local-declaration | 지역 변수를 선언합니다: var maxY = ((countY - 1) * pitchY) + padding; |
| 333 | variable-initializer | 변수의 초기값을 지정합니다: maxY = ((countY - 1) * pitchY) + padding |
| 334 | local-declaration | 지역 변수를 선언합니다: var localCorners = new[] { new Point(-padding, -padding), new Point(maxX, -padding), new Point(maxX, maxY), new Point(-padding, maxY) }; |
| 334 | variable-initializer | 변수의 초기값을 지정합니다: localCorners = new[] { new Point(-padding, -padding), new Point(maxX, -padding), new Point(maxX, maxY), new Point(-padding, maxY) } |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(-padding, -padding) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(maxX, -padding) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(maxX, maxY) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(-padding, maxY) |
| 341 | local-declaration | 지역 변수를 선언합니다: var corners = new Point[localCorners.Length]; |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: corners = new Point[localCorners.Length] |
| 342 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 342 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < localCorners.Length; index++) |
| 344 | local-declaration | 지역 변수를 선언합니다: var local = localCorners[index]; |
| 344 | variable-initializer | 변수의 초기값을 지정합니다: local = localCorners[index] |
| 345 | local-declaration | 지역 변수를 선언합니다: var x = firstX + (local.X * cos) - (local.Y * sin); |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: x = firstX + (local.X * cos) - (local.Y * sin) |
| 346 | local-declaration | 지역 변수를 선언합니다: var y = firstY + (local.X * sin) + (local.Y * cos); |
| 346 | variable-initializer | 변수의 초기값을 지정합니다: y = firstY + (local.X * sin) + (local.Y * cos) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryProjectRecipePreviewPixel(x, y, frame, scale, out var canvasX, out var canvasY, out _, out _) |
| 347 | if | 조건에 따라 분기합니다: if (!TryProjectRecipePreviewPixel(x, y, frame, scale, out var canvasX, out var canvasY, out _, out _)) |
| 349 | assignment | 값을 대상에 대입합니다: geometry = new StreamGeometry() |
| 349 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 350 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 353 | assignment | 값을 대상에 대입합니다: corners[index] = new Point(canvasX, canvasY) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(canvasX, canvasY) |
| 356 | assignment | 값을 대상에 대입합니다: geometry = new StreamGeometry() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new StreamGeometry() |
| 357 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Open() |
| 357 | variable-initializer | 변수의 초기값을 지정합니다: context = geometry.Open() |
| 357 | using | 자원 사용과 정리 범위를 지정합니다: using (var context = geometry.Open()) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.BeginFigure(corners[0], false, true) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: context.PolyLineTo(corners.Skip(1).ToArray(), true, false) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: corners.Skip(1).ToArray() |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: corners.Skip(1) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: geometry.Freeze() |
| 364 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryBuildRecipeCellBoundary"]
 N0["L342 for"]
 M -->|포함| N0
 N1["L347 if"]
 N0 -->|포함| N1
 N2["L357 using"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildHeadAssignmentMap` · L367–427

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:367–427](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L367-L427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_MAP Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildHeadAssignmentMap(System.Collections.Generic.IReadOnlyDictionary<string, string>, System.Collections.Generic.IReadOnlySet<int>, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, bool) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_MAP |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| selectedHeadNos | System.Collections.Generic.IReadOnlySet<int> | None | False /  |
| headLayout | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT | None | False /  |
| manualMof | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7170–7170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7170-L7170) | CHeadAssignmentPreviewBuilder.BuildHeadAssignmentMap | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 369 | ReadManualHeadCount | resolved | int Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadManualHeadCount(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:74 |
| 370 | ReadScannerReferenceOffsetX | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadScannerReferenceOffsetX(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:77 |
| 371 | CreateGlassFrame | resolved | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateGlassFrame(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:466 |
| 372 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 373 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 374 | BuildEnabledHeadNumbers | resolved | System.Collections.Generic.IReadOnlyList<int> Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildEnabledHeadNumbers(System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:13 |
| 375 | new List<ST_HEAD_ASSIGNMENT_AREA> | resolved | System.Collections.Generic.List<Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_AREA>.List(int) |
| 403 | selectedHeadNos.Contains | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlySet<int>.Contains(int) |
| 407 | GetHeadRect | resolved | (double Left, double Top, double Width, double Height, double LabelLeft, double LabelWidth) GetHeadRect(int) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:376 |
| 408 | areas.Add | resolved | void System.Collections.Generic.List<Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_AREA>.Add(Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_AREA) |
| 408 | new ST_HEAD_ASSIGNMENT_AREA | resolved | Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_AREA.ST_HEAD_ASSIGNMENT_AREA(int, string, double, double, double, double, double, double, bool, int, Brush, Brush, Thickness, double) · Drilling.UI/Menu/Menus/CMenuMain.cs:3595 |
| 419 | CreateHeadBrush | resolved | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateHeadBrush(int, byte) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:499 |
| 420 | CreateHeadBrush | resolved | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateHeadBrush(int, byte) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:499 |
| 421 | new Thickness | unresolved | None |
| 426 | new ST_HEAD_ASSIGNMENT_MAP | resolved | Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_MAP.ST_HEAD_ASSIGNMENT_MAP(System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_HEAD_ASSIGNMENT_AREA>) · Drilling.UI/Menu/Menus/CMenuMain.cs:3540 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadManualHeadCount(parameters) |
| 369 | conditional-expression | 조건에 따라 결과식을 선택합니다: manualMof ? ReadManualHeadCount(parameters) : 8 |
| 369 | local-declaration | 지역 변수를 선언합니다: var headCount = manualMof ? ReadManualHeadCount(parameters) : 8; |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: headCount = manualMof ? ReadManualHeadCount(parameters) : 8 |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadScannerReferenceOffsetX(parameters) |
| 370 | conditional-expression | 조건에 따라 결과식을 선택합니다: manualMof ? ReadScannerReferenceOffsetX(parameters) : 0.0 |
| 370 | local-declaration | 지역 변수를 선언합니다: var scannerReferenceOffsetX = manualMof ? ReadScannerReferenceOffsetX(parameters) : 0.0; |
| 370 | variable-initializer | 변수의 초기값을 지정합니다: scannerReferenceOffsetX = manualMof ? ReadScannerReferenceOffsetX(parameters) : 0.0 |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateGlassFrame(parameters) |
| 371 | local-declaration | 지역 변수를 선언합니다: var frame = CreateGlassFrame(parameters); |
| 371 | variable-initializer | 변수의 초기값을 지정합니다: frame = CreateGlassFrame(parameters) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 372 | local-declaration | 지역 변수를 선언합니다: var glassWidth = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X"); |
| 372 | variable-initializer | 변수의 초기값을 지정합니다: glassWidth = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_X") |
| 373 | local-declaration | 지역 변수를 선언합니다: var akMarginX = ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_X"); |
| 373 | variable-initializer | 변수의 초기값을 지정합니다: akMarginX = ReadDoubleAny(parameters, double.NaN, "AK_MARGIN_X") |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildEnabledHeadNumbers(parameters, headCount) |
| 374 | local-declaration | 지역 변수를 선언합니다: var activeHeadNos = BuildEnabledHeadNumbers(parameters, headCount); |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: activeHeadNos = BuildEnabledHeadNumbers(parameters, headCount) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_HEAD_ASSIGNMENT_AREA>(activeHeadNos.Count) |
| 375 | local-declaration | 지역 변수를 선언합니다: var areas = new List<ST_HEAD_ASSIGNMENT_AREA>(activeHeadNos.Count); |
| 375 | variable-initializer | 변수의 초기값을 지정합니다: areas = new List<ST_HEAD_ASSIGNMENT_AREA>(activeHeadNos.Count) |
| 401 | foreach | 컬렉션 요소를 순회합니다: foreach (var headNo in activeHeadNos) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selectedHeadNos.Contains(headNo) |
| 403 | local-declaration | 지역 변수를 선언합니다: var isSelected = selectedHeadNos.Contains(headNo); |
| 403 | variable-initializer | 변수의 초기값을 지정합니다: isSelected = selectedHeadNos.Contains(headNo) |
| 404 | local-declaration | 지역 변수를 선언합니다: var hasSelectedHead = selectedHeadNos.Count > 0; |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: hasSelectedHead = selectedHeadNos.Count > 0 |
| 405 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasSelectedHead ? isSelected ? (byte)48 : (byte)8 : (byte)18 |
| 405 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelected ? (byte)48 : (byte)8 |
| 405 | local-declaration | 지역 변수를 선언합니다: var fillAlpha = hasSelectedHead ? isSelected ? (byte)48 : (byte)8 : (byte)18; |
| 405 | variable-initializer | 변수의 초기값을 지정합니다: fillAlpha = hasSelectedHead ? isSelected ? (byte)48 : (byte)8 : (byte)18 |
| 406 | conditional-expression | 조건에 따라 결과식을 선택합니다: hasSelectedHead ? isSelected ? (byte)255 : (byte)105 : (byte)180 |
| 406 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelected ? (byte)255 : (byte)105 |
| 406 | local-declaration | 지역 변수를 선언합니다: var strokeAlpha = hasSelectedHead ? isSelected ? (byte)255 : (byte)105 : (byte)180; |
| 406 | variable-initializer | 변수의 초기값을 지정합니다: strokeAlpha = hasSelectedHead ? isSelected ? (byte)255 : (byte)105 : (byte)180 |
| 407 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetHeadRect(headNo) |
| 407 | local-declaration | 지역 변수를 선언합니다: var rect = GetHeadRect(headNo); |
| 407 | variable-initializer | 변수의 초기값을 지정합니다: rect = GetHeadRect(headNo) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: areas.Add(new ST_HEAD_ASSIGNMENT_AREA( headNo, $"HEAD {headNo:00}", rect.Left, rect.Top, rect.Width, rect.Height, rect.LabelLeft, rect.LabelWidth, isSelected, 0, CreateHeadBrush(headNo, fillAlpha), CreateHeadBrush(headNo… |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_HEAD_ASSIGNMENT_AREA( headNo, $"HEAD {headNo:00}", rect.Left, rect.Top, rect.Width, rect.Height, rect.LabelLeft, rect.LabelWidth, isSelected, 0, CreateHeadBrush(headNo, fillAlpha), CreateHeadBrush(headNo, strokeAl… |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadBrush(headNo, fillAlpha) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateHeadBrush(headNo, strokeAlpha) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thickness(isSelected ? 2.3 : 1.1) |
| 421 | conditional-expression | 조건에 따라 결과식을 선택합니다: isSelected ? 2.3 : 1.1 |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_HEAD_ASSIGNMENT_MAP(areas) |
| 426 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_HEAD_ASSIGNMENT_MAP(areas); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BuildHeadAssignmentMap"]
 N0["L401 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `GetHeadRect` · L376–399

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:376–399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L376-L399)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double Left, double Top, double Width, double Height, double LabelLeft, double LabelWidth) GetHeadRect(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | (double Left, double Top, double Width, double Height, double LabelLeft, double LabelWidth) |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:407–407](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L407-L407) | GetHeadRect | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 378 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 378 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 384 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 389 | GetPreviewHeadRange | resolved | (double StartX, double EndX, double CenterX) Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.GetPreviewHeadRange(int, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT, double) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:284 |
| 393 | Math.Max | resolved | double System.Math.Max(double, double) |
| 396 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 397 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 398 | Math.Max | resolved | double System.Math.Max(double, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassWidth) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(akMarginX) |
| 378 | if | 조건에 따라 분기합니다: if (!double.IsFinite(glassWidth) &#124;&#124; !double.IsFinite(akMarginX) &#124;&#124; glassWidth <= 0.0) |
| 380 | return | 호출자에게 값 또는 제어를 반환합니다: return (frame.CanvasLeft, frame.CanvasTop, 0.0, frame.Height, frame.CanvasLeft, 0.0); |
| 383 | local-declaration | 지역 변수를 선언합니다: var scale = frame.Width / glassWidth; |
| 383 | variable-initializer | 변수의 초기값을 지정합니다: scale = frame.Width / glassWidth |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(scale) |
| 384 | if | 조건에 따라 분기합니다: if (!double.IsFinite(scale) &#124;&#124; scale <= 0.0) |
| 386 | return | 호출자에게 값 또는 제어를 반환합니다: return (frame.CanvasLeft, frame.CanvasTop, 0.0, frame.Height, frame.CanvasLeft, 0.0); |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetPreviewHeadRange(headNo, headLayout, akMarginX) |
| 389 | local-declaration | 지역 변수를 선언합니다: var range = GetPreviewHeadRange(headNo, headLayout, akMarginX); |
| 389 | variable-initializer | 변수의 초기값을 지정합니다: range = GetPreviewHeadRange(headNo, headLayout, akMarginX) |
| 391 | local-declaration | 지역 변수를 선언합니다: var left = frame.CanvasLeft + ((range.StartX - scannerReferenceOffsetX) * scale); |
| 391 | variable-initializer | 변수의 초기값을 지정합니다: left = frame.CanvasLeft + ((range.StartX - scannerReferenceOffsetX) * scale) |
| 392 | local-declaration | 지역 변수를 선언합니다: var top = frame.CanvasTop; |
| 392 | variable-initializer | 변수의 초기값을 지정합니다: top = frame.CanvasTop |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0.0, (range.EndX - range.StartX) * scale) |
| 393 | local-declaration | 지역 변수를 선언합니다: var width = Math.Max(0.0, (range.EndX - range.StartX) * scale); |
| 393 | variable-initializer | 변수의 초기값을 지정합니다: width = Math.Max(0.0, (range.EndX - range.StartX) * scale) |
| 394 | local-declaration | 지역 변수를 선언합니다: var centerX = range.CenterX - scannerReferenceOffsetX; |
| 394 | variable-initializer | 변수의 초기값을 지정합니다: centerX = range.CenterX - scannerReferenceOffsetX |
| 395 | local-declaration | 지역 변수를 선언합니다: var centerCanvasX = frame.CanvasLeft + (centerX * scale); |
| 395 | variable-initializer | 변수의 초기값을 지정합니다: centerCanvasX = frame.CanvasLeft + (centerX * scale) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp((range.EndX - range.StartX) * scale, 36.0, 96.0) |
| 396 | local-declaration | 지역 변수를 선언합니다: var labelWidth = Math.Clamp((range.EndX - range.StartX) * scale, 36.0, 96.0); |
| 396 | variable-initializer | 변수의 초기값을 지정합니다: labelWidth = Math.Clamp((range.EndX - range.StartX) * scale, 36.0, 96.0) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(centerCanvasX - (labelWidth / 2.0), 0.0, 860.0 - labelWidth) |
| 397 | local-declaration | 지역 변수를 선언합니다: var labelLeft = Math.Clamp(centerCanvasX - (labelWidth / 2.0), 0.0, 860.0 - labelWidth); |
| 397 | variable-initializer | 변수의 초기값을 지정합니다: labelLeft = Math.Clamp(centerCanvasX - (labelWidth / 2.0), 0.0, 860.0 - labelWidth) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(4.0, frame.Height) |
| 398 | return | 호출자에게 값 또는 제어를 반환합니다: return (left, top, width, Math.Max(4.0, frame.Height), labelLeft, labelWidth); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetHeadRect"]
 N0["L378 if"]
 M -->|포함| N0
 N1["L384 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadHeadPositionX` · L429–436

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:429–436](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L429-L436)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadHeadPositionX(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| headNo | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:527–527](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L527-L527) | ReadHeadPositionX | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 433 | ReadSettingDouble | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadSettingDouble(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:438 |
| 434 | ReadSettingDouble | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadSettingDouble(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:438 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 431 | local-declaration | 지역 변수를 선언합니다: const double fallbackHead1PositionX = -5.0; |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: fallbackHead1PositionX = -5.0 |
| 432 | local-declaration | 지역 변수를 선언합니다: const double fallbackHeadGapX = 200.0; |
| 432 | variable-initializer | 변수의 초기값을 지정합니다: fallbackHeadGapX = 200.0 |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSettingDouble(settings, fallbackHead1PositionX, "H01_AK_POSITION_X") |
| 433 | local-declaration | 지역 변수를 선언합니다: var head1PositionX = ReadSettingDouble(settings, fallbackHead1PositionX, "H01_AK_POSITION_X"); |
| 433 | variable-initializer | 변수의 초기값을 지정합니다: head1PositionX = ReadSettingDouble(settings, fallbackHead1PositionX, "H01_AK_POSITION_X") |
| 434 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSettingDouble(settings, fallbackHeadGapX, "HeadGapX") |
| 434 | local-declaration | 지역 변수를 선언합니다: var headGapX = ReadSettingDouble(settings, fallbackHeadGapX, "HeadGapX"); |
| 434 | variable-initializer | 변수의 초기값을 지정합니다: headGapX = ReadSettingDouble(settings, fallbackHeadGapX, "HeadGapX") |
| 435 | return | 호출자에게 값 또는 제어를 반환합니다: return head1PositionX + ((headNo - 1) * headGapX); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadSettingDouble` · L438–459

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:438–459](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L438-L459)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadSettingDouble(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, double, params string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |
| defaultValue | double | None | False /  |
| keys | string[] | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:433–433](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L433-L433) | ReadSettingDouble | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:434–434](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L434-L434) | ReadSettingDouble | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:529–529](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L529-L529) | ReadSettingDouble | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 447 | keys.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 452 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 440 | foreach | 컬렉션 요소를 순회합니다: foreach (var setting in settings) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Any(MatchesItem) |
| 447 | if | 조건에 따라 분기합니다: if (!keys.Any(MatchesItem)) |
| 449 | continue | 다음 반복으로 진행합니다: continue; |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(setting.Value, NumberStyles.Float, CultureInfo.InvariantCulture, out var parsed) |
| 452 | if | 조건에 따라 분기합니다: if (double.TryParse(setting.Value, NumberStyles.Float, CultureInfo.InvariantCulture, out var parsed)) |
| 454 | return | 호출자에게 값 또는 제어를 반환합니다: return parsed; |
| 458 | return | 호출자에게 값 또는 제어를 반환합니다: return defaultValue; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadSettingDouble"]
 N0["L440 foreach"]
 M -->|포함| N0
 N1["L447 if"]
 N0 -->|포함| N1
 N2["L452 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `MatchesItem` · L442–445

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:442–445](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L442-L445)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool MatchesItem(string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 444 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 444 | key.Equals | resolved | bool string.Equals(string?, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase) |
| 444 | return | 호출자에게 값 또는 제어를 반환합니다: return key.Equals(setting.Key, StringComparison.OrdinalIgnoreCase) &#124;&#124; key.Equals(setting.Name, StringComparison.OrdinalIgnoreCase); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadNullableDoubleAny` · L461–464

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:461–464](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L461-L464)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadNullableDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:115–115](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L115-L115) | ReadNullableDoubleAny | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 463 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 463 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var value) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var parsed) |
| 463 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var parsed) ? parsed : null |
| 463 | return | 호출자에게 값 또는 제어를 반환합니다: return parameters.TryGetValue(key, out var value) && double.TryParse(value, NumberStyles.Float, CultureInfo.InvariantCulture, out var parsed) ? parsed : null; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateGlassFrame` · L466–490

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:466–490](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L466-L490)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateGlassFrame(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L92-L92) | CreateGlassFrame | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:371–371](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L371-L371) | CreateGlassFrame | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 472 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 473 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 474 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 474 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 476 | new ST_GLASS_PREVIEW_FRAME | resolved | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME.ST_GLASS_PREVIEW_FRAME(double, double, double, double) · Drilling.UI/Menu/Menus/CMenuMain.cs:3566 |
| 479 | Math.Min | resolved | double System.Math.Min(double, double) |
| 484 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 484 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 484 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 484 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 484 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 486 | new ST_GLASS_PREVIEW_FRAME | resolved | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME.ST_GLASS_PREVIEW_FRAME(double, double, double, double) · Drilling.UI/Menu/Menus/CMenuMain.cs:3566 |
| 489 | new ST_GLASS_PREVIEW_FRAME | resolved | Drilling.UI.Menu.Menus.ST_GLASS_PREVIEW_FRAME.ST_GLASS_PREVIEW_FRAME(double, double, double, double) · Drilling.UI/Menu/Menus/CMenuMain.cs:3566 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 468 | local-declaration | 지역 변수를 선언합니다: const double maxLeft = 44.0; |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: maxLeft = 44.0 |
| 469 | local-declaration | 지역 변수를 선언합니다: const double maxTop = 62.0; |
| 469 | variable-initializer | 변수의 초기값을 지정합니다: maxTop = 62.0 |
| 470 | local-declaration | 지역 변수를 선언합니다: const double maxWidth = 772.0; |
| 470 | variable-initializer | 변수의 초기값을 지정합니다: maxWidth = 772.0 |
| 471 | local-declaration | 지역 변수를 선언합니다: const double maxHeight = 420.0; |
| 471 | variable-initializer | 변수의 초기값을 지정합니다: maxHeight = 420.0 |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 472 | local-declaration | 지역 변수를 선언합니다: var glassSizeX = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X"); |
| 472 | variable-initializer | 변수의 초기값을 지정합니다: glassSizeX = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y") |
| 473 | local-declaration | 지역 변수를 선언합니다: var glassSizeY = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y"); |
| 473 | variable-initializer | 변수의 초기값을 지정합니다: glassSizeY = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y") |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassSizeX) |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassSizeY) |
| 474 | if | 조건에 따라 분기합니다: if (!double.IsFinite(glassSizeX) &#124;&#124; !double.IsFinite(glassSizeY) &#124;&#124; glassSizeX <= 0.0 &#124;&#124; glassSizeY <= 0.0) |
| 476 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_GLASS_PREVIEW_FRAME(maxLeft, maxTop, maxWidth, maxHeight) |
| 476 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_GLASS_PREVIEW_FRAME(maxLeft, maxTop, maxWidth, maxHeight); |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Min(maxWidth / glassSizeX, maxHeight / glassSizeY) |
| 479 | local-declaration | 지역 변수를 선언합니다: var scale = Math.Min(maxWidth / glassSizeX, maxHeight / glassSizeY); |
| 479 | variable-initializer | 변수의 초기값을 지정합니다: scale = Math.Min(maxWidth / glassSizeX, maxHeight / glassSizeY) |
| 480 | local-declaration | 지역 변수를 선언합니다: var width = glassSizeX * scale; |
| 480 | variable-initializer | 변수의 초기값을 지정합니다: width = glassSizeX * scale |
| 481 | local-declaration | 지역 변수를 선언합니다: var height = glassSizeY * scale; |
| 481 | variable-initializer | 변수의 초기값을 지정합니다: height = glassSizeY * scale |
| 482 | local-declaration | 지역 변수를 선언합니다: var left = maxLeft + (maxWidth - width) / 2.0; |
| 482 | variable-initializer | 변수의 초기값을 지정합니다: left = maxLeft + (maxWidth - width) / 2.0 |
| 483 | local-declaration | 지역 변수를 선언합니다: var top = maxTop + (maxHeight - height) / 2.0; |
| 483 | variable-initializer | 변수의 초기값을 지정합니다: top = maxTop + (maxHeight - height) / 2.0 |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(scale) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(width) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(height) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(left) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(top) |
| 484 | if | 조건에 따라 분기합니다: if (!double.IsFinite(scale) &#124;&#124; scale <= 0.0 &#124;&#124; !double.IsFinite(width) &#124;&#124; !double.IsFinite(height) &#124;&#124; !double.IsFinite(left) &#124;&#124; !double.IsFinite(top) &#124;&#124; width <= 0.0 &#124;&#124; height <= 0.0) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_GLASS_PREVIEW_FRAME(maxLeft, maxTop, maxWidth, maxHeight) |
| 486 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_GLASS_PREVIEW_FRAME(maxLeft, maxTop, maxWidth, maxHeight); |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_GLASS_PREVIEW_FRAME(left, top, width, height) |
| 489 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_GLASS_PREVIEW_FRAME(left, top, width, height); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateGlassFrame"]
 N0["L474 if"]
 M -->|포함| N0
 N1["L484 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FormatGlassSizeText` · L492–497

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:492–497](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L492-L497)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.FormatGlassSizeText(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7172–7172](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7172-L7172) | CHeadAssignmentPreviewBuilder.FormatGlassSizeText | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 494 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 495 | ReadDoubleAny | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadDoubleAny(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:61 |
| 496 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 496 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 494 | local-declaration | 지역 변수를 선언합니다: var glassSizeX = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X"); |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: glassSizeX = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_X") |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y") |
| 495 | local-declaration | 지역 변수를 선언합니다: var glassSizeY = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y"); |
| 495 | variable-initializer | 변수의 초기값을 지정합니다: glassSizeY = ReadDoubleAny(parameters, 0.0, "GLASS_SIZE_Y") |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassSizeX) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(glassSizeY) |
| 496 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(glassSizeX) && double.IsFinite(glassSizeY) && glassSizeX > 0.0 && glassSizeY > 0.0 ? $"Glass {glassSizeX:0.#} x {glassSizeY:0.#} mm" : "Glass size fallback" |
| 496 | return | 호출자에게 값 또는 제어를 반환합니다: return double.IsFinite(glassSizeX) && double.IsFinite(glassSizeY) && glassSizeX > 0.0 && glassSizeY > 0.0 ? $"Glass {glassSizeX:0.#} x {glassSizeY:0.#} mm" : "Glass size fallback"; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateHeadBrush` · L499–514

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:499–514](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L499-L514)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateHeadBrush(int, byte) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| alpha | byte | None | True / 255 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L196-L196) | CreateHeadBrush | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L199-L199) | CreateHeadBrush | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:419–419](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L419-L419) | CreateHeadBrush | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:420–420](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L420-L420) | CreateHeadBrush | False |
| [Drilling.UI/Menu/Menus/CMenuMain.cs:2250–2250](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMain.cs#L2250-L2250) | CHeadAssignmentPreviewBuilder.CreateHeadBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 503 | Color.FromRgb | unresolved | None |
| 504 | Color.FromRgb | unresolved | None |
| 505 | Color.FromRgb | unresolved | None |
| 506 | Color.FromRgb | unresolved | None |
| 507 | Color.FromRgb | unresolved | None |
| 508 | Color.FromRgb | unresolved | None |
| 509 | Color.FromRgb | unresolved | None |
| 510 | Color.FromRgb | unresolved | None |
| 512 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 513 | CreateBrush | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 501 | local-declaration | 지역 변수를 선언합니다: var palette = new[] { Color.FromRgb(96, 132, 164), Color.FromRgb(105, 150, 126), Color.FromRgb(161, 132, 83), Color.FromRgb(151, 105, 123), Color.FromRgb(95, 142, 140), Color.FromRgb(131, 123, 164), Color.FromRgb(151, 116, 86), Co |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: palette = new[] { Color.FromRgb(96, 132, 164), Color.FromRgb(105, 150, 126), Color.FromRgb(161, 132, 83), Color.FromRgb(151, 105, 123), Color.FromRgb(95, 142, 140), Color.FromRgb(131, 123, 164), Color.FromRgb(151, 116, 86), Color. |
| 503 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(96, 132, 164) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(105, 150, 126) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(161, 132, 83) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(151, 105, 123) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(95, 142, 140) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(131, 123, 164) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(151, 116, 86) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromRgb(92, 119, 156) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(headNo, 1, palette.Length) |
| 512 | local-declaration | 지역 변수를 선언합니다: var color = palette[Math.Clamp(headNo, 1, palette.Length) - 1]; |
| 512 | variable-initializer | 변수의 초기값을 지정합니다: color = palette[Math.Clamp(headNo, 1, palette.Length) - 1] |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateBrush(color.R, color.G, color.B, alpha) |
| 513 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateBrush(color.R, color.G, color.B, alpha); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateBrush` · L516–521

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:516–521](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L516-L521)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.CreateBrush(byte, byte, byte, byte) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| red | byte | None | False /  |
| green | byte | None | False /  |
| blue | byte | None | False /  |
| alpha | byte | None | True / 255 |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L195-L195) | CreateBrush | False |
| [Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L198-L198) | CreateBrush | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 518 | new SolidColorBrush | unresolved | None |
| 518 | Color.FromArgb | unresolved | None |
| 519 | brush.Freeze | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new SolidColorBrush(Color.FromArgb(alpha, red, green, blue)) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Color.FromArgb(alpha, red, green, blue) |
| 518 | local-declaration | 지역 변수를 선언합니다: var brush = new SolidColorBrush(Color.FromArgb(alpha, red, green, blue)); |
| 518 | variable-initializer | 변수의 초기값을 지정합니다: brush = new SolidColorBrush(Color.FromArgb(alpha, red, green, blue)) |
| 519 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: brush.Freeze() |
| 520 | return | 호출자에게 값 또는 제어를 반환합니다: return brush; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BuildHeadLayout` · L523–535

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:523–535](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L523-L535)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.BuildHeadLayout(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6439–6439](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6439-L6439) | CHeadAssignmentPreviewBuilder.BuildHeadLayout | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:6930–6930](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L6930-L6930) | CHeadAssignmentPreviewBuilder.BuildHeadLayout | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8025–8025](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8025-L8025) | CHeadAssignmentPreviewBuilder.BuildHeadLayout | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:8224–8224](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L8224-L8224) | CHeadAssignmentPreviewBuilder.BuildHeadLayout | False |
| [Drilling.UI/Menu/Menus/CMenuMain.cs:2215–2215](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuMain.cs#L2215-L2215) | CHeadAssignmentPreviewBuilder.BuildHeadLayout | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7134–7134](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7134-L7134) | CHeadAssignmentPreviewBuilder.BuildHeadLayout | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:4767–4767](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L4767-L4767) | CHeadAssignmentPreviewBuilder.BuildHeadLayout | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 533 | Enumerable.Range(1, 8).Select(BuildPreview).ToArray | resolved | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD[] System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD>.ToArray<Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD>() |
| 533 | Enumerable.Range(1, 8).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD>(System.Func<int, Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD>) |
| 533 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 534 | new ST_PREVIEW_HEAD_LAYOUT | resolved | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_LAYOUT.ST_PREVIEW_HEAD_LAYOUT(System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD>) · Drilling.UI/Menu/Menus/CMenuMain.cs:3551 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(BuildPreview).ToArray() |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(BuildPreview) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8) |
| 533 | local-declaration | 지역 변수를 선언합니다: var fields = Enumerable.Range(1, 8).Select(BuildPreview).ToArray(); |
| 533 | variable-initializer | 변수의 초기값을 지정합니다: fields = Enumerable.Range(1, 8).Select(BuildPreview).ToArray() |
| 534 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_PREVIEW_HEAD_LAYOUT(fields) |
| 534 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_PREVIEW_HEAD_LAYOUT(fields); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `BuildPreview` · L525–531

[Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:525–531](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs#L525-L531)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD BuildPreview(int) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:184:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 527 | ReadHeadPositionX | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadHeadPositionX(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:429 |
| 529 | ReadSettingDouble | resolved | double Drilling.UI.Menu.Menus.CHeadAssignmentPreviewBuilder.ReadSettingDouble(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, double, params string[]) · Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs:438 |
| 530 | new ST_PREVIEW_HEAD_FIELD | resolved | Drilling.UI.Menu.Menus.ST_PREVIEW_HEAD_FIELD.ST_PREVIEW_HEAD_FIELD(int, double, double) · Drilling.UI/Menu/Menus/CMenuMain.cs:3565 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 527 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadHeadPositionX(settings, headNo) |
| 527 | local-declaration | 지역 변수를 선언합니다: var position = ReadHeadPositionX(settings, headNo); |
| 527 | variable-initializer | 변수의 초기값을 지정합니다: position = ReadHeadPositionX(settings, headNo) |
| 528 | local-declaration | 지역 변수를 선언합니다: const double fallbackWidthX = 110.0; |
| 528 | variable-initializer | 변수의 초기값을 지정합니다: fallbackWidthX = 110.0 |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadSettingDouble(settings, fallbackWidthX, $"H{headNo:00}_SCAN_FIELD_WIDTH_X", $"H{headNo:00}_HEAD_FIELD_WIDTH_X") |
| 529 | local-declaration | 지역 변수를 선언합니다: var widthX = ReadSettingDouble(settings, fallbackWidthX, $"H{headNo:00}_SCAN_FIELD_WIDTH_X", $"H{headNo:00}_HEAD_FIELD_WIDTH_X"); |
| 529 | variable-initializer | 변수의 초기값을 지정합니다: widthX = ReadSettingDouble(settings, fallbackWidthX, $"H{headNo:00}_SCAN_FIELD_WIDTH_X", $"H{headNo:00}_HEAD_FIELD_WIDTH_X") |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_PREVIEW_HEAD_FIELD(headNo, position, widthX > 0.0 ? widthX : fallbackWidthX) |
| 530 | conditional-expression | 조건에 따라 결과식을 선택합니다: widthX > 0.0 ? widthX : fallbackWidthX |
| 530 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_PREVIEW_HEAD_FIELD(headNo, position, widthX > 0.0 ? widthX : fallbackWidthX); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CHeadAssignmentPreviewBuilder.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
