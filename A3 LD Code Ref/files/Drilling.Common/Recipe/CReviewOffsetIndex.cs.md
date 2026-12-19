# Drilling.Common/Recipe/CReviewOffsetIndex.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | b9b85ed620b53fac8d0faa3f298f9532a1f16c522d004d7bee2bf8df6754489c |
| 파일 분류 | code |
| 원본 크기/행 | 3,963 bytes / 80 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/1a11b5b9ba8d895de87e.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewOffsetIndex | ClassDeclaration | 8–18 | CReviewOffsetIndex: IReadOnlyList<ST_REVIEW_OFFSET_ROW> |
| CIndexedReviewParameters | ClassDeclaration | 21–80 | CIndexedReviewParameters: IReadOnlyDictionary<string, string> |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Count | PropertyDeclaration | L11–11 | int Drilling.Common.Recipe.CReviewOffsetIndex.Count |
| this[] | IndexerDeclaration | L12–12 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Recipe.CReviewOffsetIndex.this[int] |
| Find | MethodDeclaration | L13–14 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? Drilling.Common.Recipe.CReviewOffsetIndex.Find(int, string) |
| GetEnumerator | MethodDeclaration | L15–16 | System.Collections.Generic.IEnumerator<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetIndex.GetEnumerator() |
| System.Collections.IEnumerable.GetEnumerator | MethodDeclaration | L17–17 | System.Collections.IEnumerator Drilling.Common.Recipe.CReviewOffsetIndex.System.Collections.IEnumerable.GetEnumerator() |
| Settings | PropertyDeclaration | L23–23 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CIndexedReviewParameters.Settings |
| get_Settings | GetAccessorDeclaration | L23–23 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CIndexedReviewParameters.Settings.get |
| Index | PropertyDeclaration | L24–24 | Drilling.Common.Recipe.CReviewOffsetIndex Drilling.Common.Recipe.CIndexedReviewParameters.Index |
| get_Index | GetAccessorDeclaration | L24–24 | Drilling.Common.Recipe.CReviewOffsetIndex Drilling.Common.Recipe.CIndexedReviewParameters.Index.get |
| .ctor | ConstructorDeclaration | L26–33 | Drilling.Common.Recipe.CIndexedReviewParameters.CIndexedReviewParameters(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Recipe.CReviewOffsetIndex) |
| Count | PropertyDeclaration | L35–35 | int Drilling.Common.Recipe.CIndexedReviewParameters.Count |
| Keys | PropertyDeclaration | L36–36 | System.Collections.Generic.IEnumerable<string> Drilling.Common.Recipe.CIndexedReviewParameters.Keys |
| Values | PropertyDeclaration | L37–37 | System.Collections.Generic.IEnumerable<string> Drilling.Common.Recipe.CIndexedReviewParameters.Values |
| this[] | IndexerDeclaration | L38–38 | string Drilling.Common.Recipe.CIndexedReviewParameters.this[string] |
| ContainsKey | MethodDeclaration | L39–39 | bool Drilling.Common.Recipe.CIndexedReviewParameters.ContainsKey(string) |
| Field | MethodDeclaration | L41–48 | string Drilling.Common.Recipe.CIndexedReviewParameters.Field(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string) |
| TryGetValue | MethodDeclaration | L50–65 | bool Drilling.Common.Recipe.CIndexedReviewParameters.TryGetValue(string, out string) |
| GetEnumerator | MethodDeclaration | L67–78 | System.Collections.Generic.IEnumerator<System.Collections.Generic.KeyValuePair<string, string>> Drilling.Common.Recipe.CIndexedReviewParameters.GetEnumerator() |
| System.Collections.IEnumerable.GetEnumerator | MethodDeclaration | L79–79 | System.Collections.IEnumerator Drilling.Common.Recipe.CIndexedReviewParameters.System.Collections.IEnumerable.GetEnumerator() |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Count` · L11–11

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CReviewOffsetIndex.Count |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:223:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### IndexerDeclaration `this[]` · L12–12

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Recipe.CReviewOffsetIndex.this[int] |
| 접근/수식자 | Public / public, this |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:223:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| index | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Find` · L13–14

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:13–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L13-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? Drilling.Common.Recipe.CReviewOffsetIndex.Find(int, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:223:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| cell | int | None | False /  |
| shot | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L61-L61) | Index.Find | False |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:335–335](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L335-L335) | .Index.Find | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | positions.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<(int Cell, string Shot), int>.TryGetValue((int Cell, string Shot), out int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: positions.TryGetValue((cell, shot), out var i) |
| 14 | conditional-expression | 조건에 따라 결과식을 선택합니다: positions.TryGetValue((cell, shot), out var i) ? rows[i] : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetEnumerator` · L15–16

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:15–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L15-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerator<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetIndex.GetEnumerator() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IEnumerator<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:223:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L17-L17) | GetEnumerator | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | ((IEnumerable<ST_REVIEW_OFFSET_ROW>)rows).GetEnumerator | resolved · 동적 구현 선택 가능 | System.Collections.Generic.IEnumerator<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW>.GetEnumerator() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable<ST_REVIEW_OFFSET_ROW>)rows).GetEnumerator() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `System.Collections.IEnumerable.GetEnumerator` · L17–17

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.IEnumerator Drilling.Common.Recipe.CReviewOffsetIndex.System.Collections.IEnumerable.GetEnumerator() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.IEnumerator |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:223:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | GetEnumerator | resolved | System.Collections.Generic.IEnumerator<Drilling.Common.Review.ST_REVIEW_OFFSET_ROW> Drilling.Common.Recipe.CReviewOffsetIndex.GetEnumerator() · Drilling.Common/Recipe/CReviewOffsetIndex.cs:15 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetEnumerator() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Settings` · L23–23

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CIndexedReviewParameters.Settings |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Settings` · L23–23

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Recipe.CIndexedReviewParameters.Settings.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Index` · L24–24

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CReviewOffsetIndex Drilling.Common.Recipe.CIndexedReviewParameters.Index |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | Drilling.Common.Recipe.CReviewOffsetIndex |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Index` · L24–24

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CReviewOffsetIndex Drilling.Common.Recipe.CIndexedReviewParameters.Index.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | Drilling.Common.Recipe.CReviewOffsetIndex |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L26–33

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:26–33](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L26-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.CIndexedReviewParameters.CIndexedReviewParameters(System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Recipe.CReviewOffsetIndex) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| index | Drilling.Common.Recipe.CReviewOffsetIndex | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1235–1235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs#L1235-L1235) | new CIndexedReviewParameters | False |
| [Drilling.Common/Station/CStationProcess.cs:465–465](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L465-L465) | new CIndexedReviewParameters | False |
| [Drilling.Common/Station/CStationProcess.cs:1700–1700](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Station/CStationProcess.cs#L1700-L1700) | new CIndexedReviewParameters | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>, System.Collections.Generic.IEqualityComparer<string>?) |
| 30 | CReviewOffsetData.RemoveFromParameters | resolved | void Drilling.Common.Recipe.CReviewOffsetData.RemoveFromParameters(System.Collections.Generic.IDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1207 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>( parameters is CIndexedReviewParameters old ? old.Settings : parameters, StringComparer.OrdinalIgnoreCase) |
| 28 | local-declaration | 지역 변수를 선언합니다: var settings = new Dictionary<string, string>( parameters is CIndexedReviewParameters old ? old.Settings : parameters, StringComparer.OrdinalIgnoreCase); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: settings = new Dictionary<string, string>( parameters is CIndexedReviewParameters old ? old.Settings : parameters, StringComparer.OrdinalIgnoreCase) |
| 29 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters is CIndexedReviewParameters old ? old.Settings : parameters |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.RemoveFromParameters(settings) |
| 31 | assignment | 값을 대상에 대입합니다: Settings = settings |
| 32 | assignment | 값을 대상에 대입합니다: Index = index |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Count` · L35–35

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L35-L35)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Recipe.CIndexedReviewParameters.Count |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Keys` · L36–36

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L36-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<string> Drilling.Common.Recipe.CIndexedReviewParameters.Keys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<string> |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 36 | this.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Select<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: this.Select(pair => pair.Key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Values` · L37–37

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L37-L37)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerable<string> Drilling.Common.Recipe.CIndexedReviewParameters.Values |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IEnumerable<string> |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | this.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Select<System.Collections.Generic.KeyValuePair<string, string>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: this.Select(pair => pair.Value) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### IndexerDeclaration `this[]` · L38–38

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CIndexedReviewParameters.this[string] |
| 접근/수식자 | Public / public, this |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ContainsKey` · L39–39

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CIndexedReviewParameters.ContainsKey(string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 39 | TryGetValue | resolved | bool Drilling.Common.Recipe.CIndexedReviewParameters.TryGetValue(string, out string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:50 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryGetValue(key, out _) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Field` · L41–48

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:41–48](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L41-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CIndexedReviewParameters.Field(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| row | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW | None | False /  |
| field | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L63-L63) | Field | False |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L73-L73) | Field | False |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L74-L74) | Field | False |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L75-L75) | Field | False |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L76-L76) | Field | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 43 | row.ReviewOffsetX.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 44 | row.ReviewOffsetY.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 47 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 47 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 41 | switch-expression | 값별 결과식을 선택합니다: field switch { "X" => row.ReviewOffsetX.ToString("R", CultureInfo.InvariantCulture), "Y" => row.ReviewOffsetY.ToString("R", CultureInfo.InvariantCulture), "SPACE" => row.IsDesignCoordinate ? "DESIGN" : "SCANNER", "STATE" => row.Is |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ReviewOffsetX.ToString("R", CultureInfo.InvariantCulture) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: row.ReviewOffsetY.ToString("R", CultureInfo.InvariantCulture) |
| 45 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsDesignCoordinate ? "DESIGN" : "SCANNER" |
| 46 | conditional-expression | 조건에 따라 결과식을 선택합니다: row.IsMeasurementOffsetInitialized ? "INITIALIZED" : "MEASURED" |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(field)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(field) |
| 47 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(field)) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Field"]
 N0["L41 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TryGetValue` · L50–65

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:50–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L50-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CIndexedReviewParameters.TryGetValue(string, out string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |
| value | string | Out | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L38-L38) | TryGetValue | False |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L39-L39) | TryGetValue | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 52 | Settings.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 54 | key.StartsWith | resolved | bool string.StartsWith(string, System.StringComparison) |
| 55 | key.IndexOf | resolved | int string.IndexOf(char) |
| 55 | key.LastIndexOf | resolved | int string.LastIndexOf(string, System.StringComparison) |
| 57 | int.TryParse | resolved | bool int.TryParse(System.ReadOnlySpan<char>, System.Globalization.NumberStyles, System.IFormatProvider?, out int) |
| 57 | key.AsSpan | resolved | System.ReadOnlySpan<char> string?.AsSpan(int, int) |
| 59 | key[(last + marker.Length)..].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 61 | Index.Find | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW? Drilling.Common.Recipe.CReviewOffsetIndex.Find(int, string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:13 |
| 61 | key[(first + 1)..last].ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 63 | Field | resolved | string Drilling.Common.Recipe.CIndexedReviewParameters.Field(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:41 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Settings.TryGetValue(key, out value!) |
| 52 | if | 조건에 따라 분기합니다: if (Settings.TryGetValue(key, out value!)) |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 53 | local-declaration | 지역 변수를 선언합니다: const string marker = "_REVIEW_OFFSET_"; |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: marker = "_REVIEW_OFFSET_" |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.StartsWith("CELL", StringComparison.OrdinalIgnoreCase) |
| 54 | if | 조건에 따라 분기합니다: if (!key.StartsWith("CELL", StringComparison.OrdinalIgnoreCase)) |
| 54 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.IndexOf('_') |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.LastIndexOf(marker, StringComparison.OrdinalIgnoreCase) |
| 55 | local-declaration | 지역 변수를 선언합니다: int first = key.IndexOf('_'), last = key.LastIndexOf(marker, StringComparison.OrdinalIgnoreCase); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: first = key.IndexOf('_') |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: last = key.LastIndexOf(marker, StringComparison.OrdinalIgnoreCase) |
| 56 | if | 조건에 따라 분기합니다: if (first <= 4 &#124;&#124; last <= first + 1 &#124;&#124; key[4] == '0' &#124;&#124; !int.TryParse(key.AsSpan(4, first - 4), NumberStyles.None, CultureInfo.InvariantCulture, out int cell)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.TryParse(key.AsSpan(4, first - 4), NumberStyles.None, CultureInfo.InvariantCulture, out int cell) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key.AsSpan(4, first - 4) |
| 58 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key[(last + marker.Length)..].ToUpperInvariant() |
| 59 | local-declaration | 지역 변수를 선언합니다: string field = key[(last + marker.Length)..].ToUpperInvariant(); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: field = key[(last + marker.Length)..].ToUpperInvariant() |
| 60 | if | 조건에 따라 분기합니다: if (field is not ("X" or "Y" or "SPACE" or "STATE")) |
| 60 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Index.Find(cell, key[(first + 1)..last].ToUpperInvariant()) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: key[(first + 1)..last].ToUpperInvariant() |
| 61 | local-declaration | 지역 변수를 선언합니다: var row = Index.Find(cell, key[(first + 1)..last].ToUpperInvariant()); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: row = Index.Find(cell, key[(first + 1)..last].ToUpperInvariant()) |
| 62 | if | 조건에 따라 분기합니다: if (row is null) |
| 62 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 63 | assignment | 값을 대상에 대입합니다: value = Field(row, field) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field(row, field) |
| 64 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TryGetValue"]
 N0["L52 if"]
 M -->|포함| N0
 N1["L54 if"]
 M -->|포함| N1
 N2["L56 if"]
 M -->|포함| N2
 N3["L60 if"]
 M -->|포함| N3
 N4["L62 if"]
 M -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetEnumerator` · L67–78

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:67–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L67-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IEnumerator<System.Collections.Generic.KeyValuePair<string, string>> Drilling.Common.Recipe.CIndexedReviewParameters.GetEnumerator() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IEnumerator<System.Collections.Generic.KeyValuePair<string, string>> |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CReviewOffsetIndex.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L79-L79) | GetEnumerator | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 73 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 73 | Field | resolved | string Drilling.Common.Recipe.CIndexedReviewParameters.Field(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:41 |
| 74 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 74 | Field | resolved | string Drilling.Common.Recipe.CIndexedReviewParameters.Field(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:41 |
| 75 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 75 | Field | resolved | string Drilling.Common.Recipe.CIndexedReviewParameters.Field(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:41 |
| 76 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 76 | Field | resolved | string Drilling.Common.Recipe.CIndexedReviewParameters.Field(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, string) · Drilling.Common/Recipe/CReviewOffsetIndex.cs:41 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | foreach | 컬렉션 요소를 순회합니다: foreach (var pair in Settings) |
| 69 | yield | 열거값/종료를 전달합니다: yield return pair; |
| 70 | foreach | 컬렉션 요소를 순회합니다: foreach (var row in Index) |
| 72 | local-declaration | 지역 변수를 선언합니다: string prefix = $"CELL{row.CellId}_{row.ShotId}_REVIEW_OFFSET_"; |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"CELL{row.CellId}_{row.ShotId}_REVIEW_OFFSET_" |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(prefix + "X", Field(row, "X")) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field(row, "X") |
| 73 | yield | 열거값/종료를 전달합니다: yield return new(prefix + "X", Field(row, "X")); |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(prefix + "Y", Field(row, "Y")) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field(row, "Y") |
| 74 | yield | 열거값/종료를 전달합니다: yield return new(prefix + "Y", Field(row, "Y")); |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(prefix + "SPACE", Field(row, "SPACE")) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field(row, "SPACE") |
| 75 | yield | 열거값/종료를 전달합니다: yield return new(prefix + "SPACE", Field(row, "SPACE")); |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(prefix + "STATE", Field(row, "STATE")) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field(row, "STATE") |
| 76 | yield | 열거값/종료를 전달합니다: yield return new(prefix + "STATE", Field(row, "STATE")); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetEnumerator"]
 N0["L69 foreach"]
 M -->|포함| N0
 N1["L70 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `System.Collections.IEnumerable.GetEnumerator` · L79–79

[Drilling.Common/Recipe/CReviewOffsetIndex.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Recipe/CReviewOffsetIndex.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.IEnumerator Drilling.Common.Recipe.CIndexedReviewParameters.System.Collections.IEnumerable.GetEnumerator() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | System.Collections.IEnumerator |
| 소속 타입 | source:Drilling.Common/Recipe/CReviewOffsetIndex.cs:930:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 79 | GetEnumerator | resolved | System.Collections.Generic.IEnumerator<System.Collections.Generic.KeyValuePair<string, string>> Drilling.Common.Recipe.CIndexedReviewParameters.GetEnumerator() · Drilling.Common/Recipe/CReviewOffsetIndex.cs:67 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetEnumerator() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Recipe/CReviewOffsetIndex.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
