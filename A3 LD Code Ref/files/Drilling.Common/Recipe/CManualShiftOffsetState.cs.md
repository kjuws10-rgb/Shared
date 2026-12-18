# Drilling.Common/Recipe/CManualShiftOffsetState.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | a6a4590fe89a32675d466bd5e30bc20f1fe0848ef967ea8eb8004081a8c26710 |
| 파일 분류 | code |
| 원본 크기/행 | 5,381 bytes / 128 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/c2c506abd9fdd671d1a0.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| ST_MANUAL_SHIFT_OFFSET_RUN | RecordDeclaration | 8–17 | ST_MANUAL_SHIFT_OFFSET_RUN |
| CManualShiftOffsetState | ClassDeclaration | 20–128 | CManualShiftOffsetState |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunIdParameter | FieldDeclaration | L22–22 | string Drilling.Common.Recipe.CManualShiftOffsetState.RunIdParameter |
| _sync | FieldDeclaration | L23–23 | object Drilling.Common.Recipe.CManualShiftOffsetState._sync |
| _totals | FieldDeclaration | L24–24 | System.Collections.Generic.Dictionary<string, (double X, double Y)> Drilling.Common.Recipe.CManualShiftOffsetState._totals |
| _pending | FieldDeclaration | L25–25 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN? Drilling.Common.Recipe.CManualShiftOffsetState._pending |
| IsPending | PropertyDeclaration | L27–30 | bool Drilling.Common.Recipe.CManualShiftOffsetState.IsPending |
| get_IsPending | GetAccessorDeclaration | L29–29 | bool Drilling.Common.Recipe.CManualShiftOffsetState.IsPending.get |
| GetTotal | MethodDeclaration | L32–39 | (double X, double Y) Drilling.Common.Recipe.CManualShiftOffsetState.GetTotal(string) |
| Preview | MethodDeclaration | L42–46 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.Preview(string, bool, double, double) |
| Begin | MethodDeclaration | L48–59 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.Begin(string, bool, double, double) |
| Commit | MethodDeclaration | L62–73 | bool Drilling.Common.Recipe.CManualShiftOffsetState.Commit(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN) |
| Cancel | MethodDeclaration | L76–84 | bool Drilling.Common.Recipe.CManualShiftOffsetState.Cancel(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN) |
| CreateRun | MethodDeclaration | L86–96 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.CreateRun(System.Guid, string, bool, double, double) |
| NormalizeRecipeId | MethodDeclaration | L98–103 | string Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeRecipeId(string) |
| NormalizeTotal | MethodDeclaration | L105–113 | double Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeTotal(double) |
| MatchesPending | MethodDeclaration | L115–125 | bool Drilling.Common.Recipe.CManualShiftOffsetState.MatchesPending(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN?) |
| SameBits | MethodDeclaration | L127–127 | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `RunIdParameter` · L22–22

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CManualShiftOffsetState.RunIdParameter |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: RunIdParameter = "MANUAL_SHIFT_RUN_ID" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sync` · L23–23

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Recipe.CManualShiftOffsetState._sync |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: _sync = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_totals` · L24–24

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, (double X, double Y)> Drilling.Common.Recipe.CManualShiftOffsetState._totals |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, (double X, double Y)> |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | new | resolved | System.Collections.Generic.Dictionary<string, (double X, double Y)>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: _totals = new(StringComparer.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_pending` · L25–25

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN? Drilling.Common.Recipe.CManualShiftOffsetState._pending |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN? |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsPending` · L27–30

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:27–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L27-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CManualShiftOffsetState.IsPending |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsPending` · L29–29

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CManualShiftOffsetState.IsPending.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 29 | return | 호출자에게 값 또는 제어를 반환합니다: return _pending is not null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["get_IsPending"]
 N0["L29 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetTotal` · L32–39

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:32–39](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L32-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Drilling.Common.Recipe.CManualShiftOffsetState.GetTotal(string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 36 | NormalizeRecipeId | resolved | string Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeRecipeId(string) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:98 |
| 37 | _totals.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (double X, double Y)>.TryGetValue(string, out (double X, double Y)) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 34 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 36 | local-declaration | 지역 변수를 선언합니다: var key = NormalizeRecipeId(recipeId); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: key = NormalizeRecipeId(recipeId) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _totals.TryGetValue(key, out var total) |
| 37 | conditional-expression | 조건에 따라 결과식을 선택합니다: _totals.TryGetValue(key, out var total) ? total : (0.0, 0.0) |
| 37 | return | 호출자에게 값 또는 제어를 반환합니다: return _totals.TryGetValue(key, out var total) ? total : (0.0, 0.0); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetTotal"]
 N0["L34 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Preview` · L42–46

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:42–46](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L42-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.Preview(string, bool, double, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Read-only preview of committed totals. It does not reserve or consume a run.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| relative | bool | None | False /  |
| inputX | double | None | False /  |
| inputY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1849–1849](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1849-L1849) | _manualShiftOffsets.Preview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 45 | CreateRun | resolved | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.CreateRun(System.Guid, string, bool, double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:86 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 44 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRun(Guid.Empty, recipeId, relative, inputX, inputY) |
| 45 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateRun(Guid.Empty, recipeId, relative, inputX, inputY); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Preview"]
 N0["L44 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Begin` · L48–59

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:48–59](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L48-L59)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.Begin(string, bool, double, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |
| relative | bool | None | False /  |
| inputX | double | None | False /  |
| inputY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1856–1856](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1856-L1856) | _manualShiftOffsets.Begin | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L198-L198) | fallbackShiftState.Begin | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 53 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 55 | CreateRun | resolved | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.CreateRun(System.Guid, string, bool, double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:86 |
| 55 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 50 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 52 | if | 조건에 따라 분기합니다: if (_pending is not null) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("A manual Shift request is already pending.") |
| 53 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("A manual Shift request is already pending."); |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateRun(Guid.NewGuid(), recipeId, relative, inputX, inputY) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 55 | local-declaration | 지역 변수를 선언합니다: var run = CreateRun(Guid.NewGuid(), recipeId, relative, inputX, inputY); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: run = CreateRun(Guid.NewGuid(), recipeId, relative, inputX, inputY) |
| 56 | assignment | 값을 대상에 대입합니다: _pending = run |
| 57 | return | 호출자에게 값 또는 제어를 반환합니다: return run; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Begin"]
 N0["L50 lock"]
 M -->|포함| N0
 N1["L52 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Commit` · L62–73

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:62–73](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L62-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CManualShiftOffsetState.Commit(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Commit only after successful machining. A stale or altered request cannot commit.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| run | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1880–1880](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1880-L1880) | _manualShiftOffsets.Commit | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L202-L202) | fallbackShiftState.Commit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 66 | MatchesPending | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.MatchesPending(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN?) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:115 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 64 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesPending(run) |
| 66 | if | 조건에 따라 분기합니다: if (!MatchesPending(run)) |
| 66 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 67 | local-declaration | 지역 변수를 선언합니다: var accepted = _pending!; |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: accepted = _pending! |
| 69 | assignment | 값을 대상에 대입합니다: _totals[accepted.RecipeId] = (accepted.TotalX, accepted.TotalY) |
| 70 | assignment | 값을 대상에 대입합니다: _pending = null |
| 71 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Commit"]
 N0["L64 lock"]
 M -->|포함| N0
 N1["L66 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Cancel` · L76–84

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:76–84](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L76-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CManualShiftOffsetState.Cancel(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Release a cancelled/failed request without advancing its committed total.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| run | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:1863–1863](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1863-L1863) | _manualShiftOffsets.Cancel | False |
| [Drilling.UI/CRootView.cs:1882–1882](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1882-L1882) | _manualShiftOffsets.Cancel | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuManual.cs#L202-L202) | fallbackShiftState.Cancel | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 80 | MatchesPending | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.MatchesPending(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN?) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:115 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MatchesPending(run) |
| 80 | if | 조건에 따라 분기합니다: if (!MatchesPending(run)) |
| 80 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 81 | assignment | 값을 대상에 대입합니다: _pending = null |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Cancel"]
 N0["L78 lock"]
 M -->|포함| N0
 N1["L80 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateRun` · L86–96

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:86–96](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L86-L96)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN Drilling.Common.Recipe.CManualShiftOffsetState.CreateRun(System.Guid, string, bool, double, double) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| id | System.Guid | None | False /  |
| recipeId | string | None | False /  |
| relative | bool | None | False /  |
| inputX | double | None | False /  |
| inputY | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L45-L45) | CreateRun | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L55-L55) | CreateRun | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | NormalizeRecipeId | resolved | string Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeRecipeId(string) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:98 |
| 89 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 89 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 89 | nameof | unresolved | None |
| 90 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 90 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 90 | nameof | unresolved | None |
| 92 | _totals.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, (double X, double Y)>.TryGetValue(string, out (double X, double Y)) |
| 93 | NormalizeTotal | resolved | double Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeTotal(double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:105 |
| 94 | NormalizeTotal | resolved | double Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeTotal(double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:105 |
| 95 | new | resolved | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN.ST_MANUAL_SHIFT_OFFSET_RUN(System.Guid, string, bool, double, double, double, double, double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:8 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeRecipeId(recipeId) |
| 88 | local-declaration | 지역 변수를 선언합니다: var key = NormalizeRecipeId(recipeId); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: key = NormalizeRecipeId(recipeId) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(inputX) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(inputX), "Shift X must be finite.") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(inputX) |
| 89 | if | 조건에 따라 분기합니다: if (!double.IsFinite(inputX)) |
| 89 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(inputX), "Shift X must be finite."); |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(inputY) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(inputY), "Shift Y must be finite.") |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(inputY) |
| 90 | if | 조건에 따라 분기합니다: if (!double.IsFinite(inputY)) |
| 90 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(inputY), "Shift Y must be finite."); |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _totals.TryGetValue(key, out var total) |
| 92 | conditional-expression | 조건에 따라 결과식을 선택합니다: _totals.TryGetValue(key, out var total) ? total : (X: 0.0, Y: 0.0) |
| 92 | local-declaration | 지역 변수를 선언합니다: var basis = _totals.TryGetValue(key, out var total) ? total : (X: 0.0, Y: 0.0); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: basis = _totals.TryGetValue(key, out var total) ? total : (X: 0.0, Y: 0.0) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeTotal(relative ? basis.X + inputX : inputX) |
| 93 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? basis.X + inputX : inputX |
| 93 | local-declaration | 지역 변수를 선언합니다: var totalX = NormalizeTotal(relative ? basis.X + inputX : inputX); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: totalX = NormalizeTotal(relative ? basis.X + inputX : inputX) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NormalizeTotal(relative ? basis.Y + inputY : inputY) |
| 94 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? basis.Y + inputY : inputY |
| 94 | local-declaration | 지역 변수를 선언합니다: var totalY = NormalizeTotal(relative ? basis.Y + inputY : inputY); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: totalY = NormalizeTotal(relative ? basis.Y + inputY : inputY) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(id, key, relative, inputX, inputY, basis.X, basis.Y, totalX, totalY) |
| 95 | return | 호출자에게 값 또는 제어를 반환합니다: return new(id, key, relative, inputX, inputY, basis.X, basis.Y, totalX, totalY); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateRun"]
 N0["L89 if"]
 M -->|포함| N0
 N1["L90 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeRecipeId` · L98–103

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:98–103](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L98-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeRecipeId(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| recipeId | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L36-L36) | NormalizeRecipeId | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L88-L88) | NormalizeRecipeId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 100 | .Trim | resolved | string string.Trim() |
| 101 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 101 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 101 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 100 | local-declaration | 지역 변수를 선언합니다: var key = recipeId?.Trim(); |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: key = recipeId?.Trim() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(key) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("Recipe ID is required.", nameof(recipeId)) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(recipeId) |
| 101 | if | 조건에 따라 분기합니다: if (string.IsNullOrEmpty(key)) |
| 101 | throw | 예외를 발생/전달합니다: throw new ArgumentException("Recipe ID is required.", nameof(recipeId)); |
| 102 | return | 호출자에게 값 또는 제어를 반환합니다: return key; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeRecipeId"]
 N0["L101 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NormalizeTotal` · L105–113

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:105–113](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L105-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Recipe.CManualShiftOffsetState.NormalizeTotal(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L93-L93) | NormalizeTotal | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L94-L94) | NormalizeTotal | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 107 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 107 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 107 | nameof | unresolved | None |
| 109 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 110 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 110 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 111 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?, string?) |
| 111 | nameof | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(value), "Total Shift must be finite.") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(value) |
| 107 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value)) |
| 107 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(value), "Total Shift must be finite."); |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("0.000000", CultureInfo.InvariantCulture) |
| 109 | local-declaration | 지역 변수를 선언합니다: var text = value.ToString("0.000000", CultureInfo.InvariantCulture); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: text = value.ToString("0.000000", CultureInfo.InvariantCulture) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var normalized) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(normalized) |
| 110 | if | 조건에 따라 분기합니다: if (!double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var normalized) &#124;&#124; !double.IsFinite(normalized)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(value), "Serialized total Shift must be finite.") |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(value) |
| 111 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(value), "Serialized total Shift must be finite."); |
| 112 | return | 호출자에게 값 또는 제어를 반환합니다: return normalized; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NormalizeTotal"]
 N0["L107 if"]
 M -->|포함| N0
 N1["L110 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MatchesPending` · L115–125

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:115–125](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L115-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CManualShiftOffsetState.MatchesPending(Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| run | Drilling.Common.Recipe.ST_MANUAL_SHIFT_OFFSET_RUN? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L66-L66) | MatchesPending | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L80-L80) | MatchesPending | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 120 | string.Equals | resolved | bool string.Equals(string?, string?, System.StringComparison) |
| 122 | SameBits | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:127 |
| 122 | SameBits | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:127 |
| 123 | SameBits | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:127 |
| 123 | SameBits | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:127 |
| 124 | SameBits | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:127 |
| 124 | SameBits | resolved | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) · Drilling.Common/Recipe/CManualShiftOffsetState.cs:127 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 117 | local-declaration | 지역 변수를 선언합니다: var expected = _pending; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: expected = _pending |
| 118 | return | 호출자에게 값 또는 제어를 반환합니다: return expected is not null && run is not null && run.RunId != Guid.Empty && run.RunId == expected.RunId && string.Equals(run.RecipeId, expected.RecipeId, StringComparison.Ordinal) && run.IsRelative == expected.IsRelative && SameB |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Equals(run.RecipeId, expected.RecipeId, StringComparison.Ordinal) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameBits(run.InputX, expected.InputX) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameBits(run.InputY, expected.InputY) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameBits(run.BaseX, expected.BaseX) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameBits(run.BaseY, expected.BaseY) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameBits(run.TotalX, expected.TotalX) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SameBits(run.TotalY, expected.TotalY) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SameBits` · L127–127

[Drilling.Common/Recipe/CManualShiftOffsetState.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Recipe.CManualShiftOffsetState.SameBits(double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Recipe/CManualShiftOffsetState.cs:564:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| left | double | None | False /  |
| right | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L122-L122) | SameBits | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L122-L122) | SameBits | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L123-L123) | SameBits | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L123-L123) | SameBits | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L124-L124) | SameBits | False |
| [Drilling.Common/Recipe/CManualShiftOffsetState.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Recipe/CManualShiftOffsetState.cs#L124-L124) | SameBits | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 127 | BitConverter.DoubleToInt64Bits | resolved | long System.BitConverter.DoubleToInt64Bits(double) |
| 127 | BitConverter.DoubleToInt64Bits | resolved | long System.BitConverter.DoubleToInt64Bits(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BitConverter.DoubleToInt64Bits(left) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BitConverter.DoubleToInt64Bits(right) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Recipe/CManualShiftOffsetState.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
