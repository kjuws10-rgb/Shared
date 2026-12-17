# Drilling.Common/Managers/CManualMofShiftOffset.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | fdd33a6490dc69a2a7af612fc4b946e763e5d6abbe31de9b6514fec162d9bd56 |
| 파일 분류 | code |
| 원본 크기/행 | 3,838 bytes / 71 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/0f1bd6d673ad30350184.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualMofShiftOffset | ClassDeclaration | 6–71 | CManualMofShiftOffset |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| DefaultRange | FieldDeclaration | L8–8 | double Drilling.Common.Managers.CManualMofShiftOffset.DefaultRange |
| RangeUseKey | FieldDeclaration | L10–10 | string Drilling.Common.Managers.CManualMofShiftOffset.RangeUseKey |
| RangeName | FieldDeclaration | L11–11 | string Drilling.Common.Managers.CManualMofShiftOffset.RangeName |
| InvalidRangeMessage | FieldDeclaration | L12–12 | string Drilling.Common.Managers.CManualMofShiftOffset.InvalidRangeMessage |
| TryParseRange | MethodDeclaration | L14–15 | bool Drilling.Common.Managers.CManualMofShiftOffset.TryParseRange(string?, out double) |
| ReadRange | MethodDeclaration | L17–24 | double? Drilling.Common.Managers.CManualMofShiftOffset.ReadRange(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| ValidateRequest | MethodDeclaration | L26–40 | void Drilling.Common.Managers.CManualMofShiftOffset.ValidateRequest(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN, System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| ReadAxis | MethodDeclaration | L42–49 | double Drilling.Common.Managers.CManualMofShiftOffset.ReadAxis(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| RangeError | MethodDeclaration | L52–70 | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `DefaultRange` · L8–8

[Drilling.Common/Managers/CManualMofShiftOffset.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Managers.CManualMofShiftOffset.DefaultRange |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: DefaultRange = 10.0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `RangeUseKey` · L10–10

[Drilling.Common/Managers/CManualMofShiftOffset.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Managers.CManualMofShiftOffset.RangeUseKey |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: RangeUseKey = CSettingManager.ManualMofShiftOffsetRangeKey + "_USE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `RangeName` · L11–11

[Drilling.Common/Managers/CManualMofShiftOffset.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Managers.CManualMofShiftOffset.RangeName |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: RangeName = "Manual MOF Shift Offset Range" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InvalidRangeMessage` · L12–12

[Drilling.Common/Managers/CManualMofShiftOffset.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Managers.CManualMofShiftOffset.InvalidRangeMessage |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: InvalidRangeMessage = "Setting-Common-Test의 " + RangeName + " 값을 확인해 주세요. 0 이상의 유한한 숫자만 설정할 수 있습니다." |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryParseRange` · L14–15

[Drilling.Common/Managers/CManualMofShiftOffset.cs:14–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L14-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Managers.CManualMofShiftOffset.TryParseRange(string?, out double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| text | string? | None | False /  |
| range | double | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManualMofShiftOffset.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L23-L23) | TryParseRange | False |
| [Drilling.Common/Managers/CSettingManager.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CSettingManager.cs#L127-L127) | CManualMofShiftOffset.TryParseRange | False |
| [Drilling.File/JHMI/CSettingFile.cs:529–529](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/JHMI/CSettingFile.cs#L529-L529) | CManualMofShiftOffset.TryParseRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 15 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out range) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(range) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadRange` · L17–24

[Drilling.Common/Managers/CManualMofShiftOffset.cs:17–24](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L17-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Managers.CManualMofShiftOffset.ReadRange(System.Collections.Generic.IReadOnlyDictionary<string, string>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManualMofShiftOffset.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L35-L35) | ReadRange | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L60-L60) | CManualMofShiftOffset.ReadRange | False |
| [Drilling.UI/CRootView.cs:1927–1927](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L1927-L1927) | CManualMofShiftOffset.ReadRange | False |
| [Drilling.UI/CRootView.cs:2031–2031](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L2031-L2031) | CManualMofShiftOffset.ReadRange | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 21 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 23 | TryParseRange | resolved | bool Drilling.Common.Managers.CManualMofShiftOffset.TryParseRange(string?, out double) · Drilling.Common/Managers/CManualMofShiftOffset.cs:14 |
| 23 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(RangeUseKey, out var use) |
| 19 | if | 조건에 따라 분기합니다: if (parameters.TryGetValue(RangeUseKey, out var use) && use == "0") |
| 20 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(CSettingManager.ManualMofShiftOffsetRangeKey, out var text) |
| 21 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(CSettingManager.ManualMofShiftOffsetRangeKey, out var text)) |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return DefaultRange; |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryParseRange(text, out var range) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(InvalidRangeMessage) |
| 23 | conditional-expression | 조건에 따라 결과식을 선택합니다: TryParseRange(text, out var range) ? range : throw new InvalidOperationException(InvalidRangeMessage) |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return TryParseRange(text, out var range) ? range : throw new InvalidOperationException(InvalidRangeMessage); |
| 23 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(InvalidRangeMessage) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadRange"]
 N0["L19 if"]
 M -->|포함| N0
 N1["L21 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateRequest` · L26–40

[Drilling.Common/Managers/CManualMofShiftOffset.cs:26–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L26-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Managers.CManualMofShiftOffset.ValidateRequest(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN, System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| run | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN | None | False /  |
| options | System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1863–1863](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L1863-L1863) | CManualMofShiftOffset.ValidateRequest | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:3398–3398](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuManual.cs#L3398-L3398) | CManualMofShiftOffset.ValidateRequest | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 31 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 32 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 35 | ReadRange | resolved | double? Drilling.Common.Managers.CManualMofShiftOffset.ReadRange(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Managers/CManualMofShiftOffset.cs:17 |
| 36 | RangeError | resolved | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) · Drilling.Common/Managers/CManualMofShiftOffset.cs:52 |
| 37 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 38 | RangeError | resolved | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) · Drilling.Common/Managers/CManualMofShiftOffset.cs:52 |
| 39 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 28 | local-declaration | 지역 변수를 선언합니다: var limits = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: limits = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase) |
| 29 | foreach | 컬렉션 요소를 순회합니다: foreach (var option in options) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(option.Key, RangeUseKey, StringComparison.OrdinalIgnoreCase) |
| 31 | if | 조건에 따라 분기합니다: if (string.Equals(option.Key, RangeUseKey, StringComparison.OrdinalIgnoreCase) &#124;&#124; string.Equals(option.Key, CSettingManager.ManualMofShiftOffsetRangeKey, StringComparison.OrdinalIgnoreCase)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(option.Key, CSettingManager.ManualMofShiftOffsetRangeKey, StringComparison.OrdinalIgnoreCase) |
| 33 | assignment | 값을 대상에 대입합니다: limits[option.Key] = option.Value |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReadRange(limits) |
| 35 | local-declaration | 지역 변수를 선언합니다: var range = ReadRange(limits); |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: range = ReadRange(limits) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RangeError(run.InputX, run.InputY, range) |
| 36 | if | 조건에 따라 분기합니다: if (RangeError(run.InputX, run.InputY, range) is { } inputError) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(inputError) |
| 37 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(inputError); |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RangeError(run.TotalX, run.TotalY, range) |
| 38 | if | 조건에 따라 분기합니다: if (RangeError(run.TotalX, run.TotalY, range) is { } totalError) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이번 가공 누적값이 범위를 벗어났습니다.\n" + totalError) |
| 39 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이번 가공 누적값이 범위를 벗어났습니다.\n" + totalError); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateRequest"]
 N0["L29 foreach"]
 M -->|포함| N0
 N1["L31 if"]
 N0 -->|포함| N1
 N2["L36 if"]
 M -->|포함| N2
 N3["L38 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadAxis` · L42–49

[Drilling.Common/Managers/CManualMofShiftOffset.cs:42–49](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L42-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Managers.CManualMofShiftOffset.ReadAxis(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L55-L55) | CManualMofShiftOffset.ReadAxis | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L56-L56) | CManualMofShiftOffset.ReadAxis | False |
| [Drilling.Common/Station/CStationProcess.cs:3453–3453](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L3453-L3453) | CManualMofShiftOffset.ReadAxis | False |
| [Drilling.Common/Station/CStationProcess.cs:3454–3454](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L3454-L3454) | CManualMofShiftOffset.ReadAxis | False |
| [Drilling.Common/Station/CStationProcess.cs:3747–3747](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L3747-L3747) | CManualMofShiftOffset.ReadAxis | False |
| [Drilling.Common/Station/CStationProcess.cs:3748–3748](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Station/CStationProcess.cs#L3748-L3748) | CManualMofShiftOffset.ReadAxis | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 44 | parameters.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 46 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 46 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 47 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue(key, out var text) |
| 44 | if | 조건에 따라 분기합니다: if (!parameters.TryGetValue(key, out var text)) |
| 45 | return | 호출자에게 값 또는 제어를 반환합니다: return 0.0; |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 46 | if | 조건에 따라 분기합니다: if (!double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) &#124;&#124; !double.IsFinite(value)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Shift Offset 입력값을 확인해 주세요. ({key})") |
| 47 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Shift Offset 입력값을 확인해 주세요. ({key})"); |
| 48 | return | 호출자에게 값 또는 제어를 반환합니다: return value; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadAxis"]
 N0["L44 if"]
 M -->|포함| N0
 N1["L46 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RangeError` · L52–70

[Drilling.Common/Managers/CManualMofShiftOffset.cs:52–70](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L52-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.Common.Managers.CManualMofShiftOffset.RangeError(double, double, double?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.Common/Managers/CManualMofShiftOffset.cs:101:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |
| limitMm | double? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManualMofShiftOffset.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L36-L36) | RangeError | False |
| [Drilling.Common/Managers/CManualMofShiftOffset.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Managers/CManualMofShiftOffset.cs#L38-L38) | RangeError | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L61-L61) | CManualMofShiftOffset.RangeError | False |
| [Drilling.UI/CRootView.cs:2032–2032](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L2032-L2032) | CManualMofShiftOffset.RangeError | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L204-L204) | CManualMofShiftOffset.RangeError | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L258-L258) | CManualMofShiftOffset.RangeError | False |
| [Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Popup/CShiftOffsetDialog.xaml.cs#L259-L259) | CManualMofShiftOffset.RangeError | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 54 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 54 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 58 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 60 | Math.Abs | resolved | double System.Math.Abs(double) |
| 61 | Math.Abs | resolved | double System.Math.Abs(double) |
| 65 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 66 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 66 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 67 | range.ToString | resolved | string double.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |
| 54 | if | 조건에 따라 분기합니다: if (!double.IsFinite(x) &#124;&#124; !double.IsFinite(y)) |
| 55 | return | 호출자에게 값 또는 제어를 반환합니다: return "Shift Offset X, Y 입력값을 확인해 주세요."; |
| 56 | if | 조건에 따라 분기합니다: if (limitMm is not { } range) |
| 57 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(range) |
| 58 | if | 조건에 따라 분기합니다: if (!double.IsFinite(range) &#124;&#124; range < 0) |
| 59 | return | 호출자에게 값 또는 제어를 반환합니다: return InvalidRangeMessage; |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(x) |
| 60 | local-declaration | 지역 변수를 선언합니다: var invalidX = Math.Abs(x) > range; |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: invalidX = Math.Abs(x) > range |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(y) |
| 61 | local-declaration | 지역 변수를 선언합니다: var invalidY = Math.Abs(y) > range; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: invalidY = Math.Abs(y) > range |
| 62 | if | 조건에 따라 분기합니다: if (!invalidX && !invalidY) |
| 63 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"X {x} mm, Y {y} mm") |
| 65 | conditional-expression | 조건에 따라 결과식을 선택합니다: invalidX && invalidY ? FormattableString.Invariant($"X {x} mm, Y {y} mm") : invalidX ? FormattableString.Invariant($"X {x} mm") : FormattableString.Invariant($"Y {y} mm") |
| 65 | local-declaration | 지역 변수를 선언합니다: var input = invalidX && invalidY ? FormattableString.Invariant($"X {x} mm, Y {y} mm") : invalidX ? FormattableString.Invariant($"X {x} mm") : FormattableString.Invariant($"Y {y} mm"); |
| 65 | variable-initializer | 변수의 초기값을 지정합니다: input = invalidX && invalidY ? FormattableString.Invariant($"X {x} mm, Y {y} mm") : invalidX ? FormattableString.Invariant($"X {x} mm") : FormattableString.Invariant($"Y {y} mm") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"X {x} mm") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Y {y} mm") |
| 66 | conditional-expression | 조건에 따라 결과식을 선택합니다: invalidX ? FormattableString.Invariant($"X {x} mm") : FormattableString.Invariant($"Y {y} mm") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: range.ToString(CultureInfo.InvariantCulture) |
| 67 | conditional-expression | 조건에 따라 결과식을 선택합니다: range == 0 ? "0" : $"±{range.ToString(CultureInfo.InvariantCulture)}" |
| 67 | local-declaration | 지역 변수를 선언합니다: var limit = range == 0 ? "0" : $"±{range.ToString(CultureInfo.InvariantCulture)}"; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: limit = range == 0 ? "0" : $"±{range.ToString(CultureInfo.InvariantCulture)}" |
| 68 | return | 호출자에게 값 또는 제어를 반환합니다: return $"Shift Offset {input} 값이 허용 범위({limit} mm)를 벗어났습니다.\n" + $"Setting-Common-Test의 {RangeName} 값을 확인해 주세요."; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RangeError"]
 N0["L54 if"]
 M -->|포함| N0
 N1["L56 if"]
 M -->|포함| N1
 N2["L58 if"]
 M -->|포함| N2
 N3["L62 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Managers/CManualMofShiftOffset.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
