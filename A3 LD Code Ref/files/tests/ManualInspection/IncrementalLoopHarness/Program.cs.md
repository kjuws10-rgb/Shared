# tests/ManualInspection/IncrementalLoopHarness/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 1c122107b8042d701d68a1509360fc7256cf11cdd368de72070f23c7bc7853fc |
| 파일 분류 | code |
| 원본 크기/행 | 5,348 bytes / 65 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/IncrementalLoopHarness/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/9b1772351d5bb37fd083.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Check | LocalFunctionStatement | L5–5 | void Check(string, bool) |
| Same | LocalFunctionStatement | L6–6 | bool Same(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| Point | LocalFunctionStatement | L7–10 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Point(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, int, double, double, string, string) |
| Load | LocalFunctionStatement | L11–12 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[], System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| Commit | LocalFunctionStatement | L13–14 | void Commit(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |

## 멤버별 상세 계약·호출·처리 해설

### LocalFunctionStatement `Check` · L5–5

[tests/ManualInspection/IncrementalLoopHarness/Program.cs:5–5](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/IncrementalLoopHarness/Program.cs#L5-L5)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Check(string, bool) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | (최상위) |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| ok | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 5 | checks.Add | resolved | void System.Collections.Generic.List<object>.Add(object) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 5 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: checks.Add(new{name,passed=ok}) |
| 5 | if | 조건에 따라 분기합니다: if (!ok) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Check"]
 N0["L5 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Same` · L6–6

[tests/ManualInspection/IncrementalLoopHarness/Program.cs:6–6](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/IncrementalLoopHarness/Program.cs#L6-L6)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Same(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | bool |
| 소속 타입 | (최상위) |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| a | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| b | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 6 | Math.Abs | resolved | double System.Math.Abs(double) |
| 6 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 6 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(a.XUm-b.XUm) |
| 6 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(a.YUm-b.YUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Point` · L7–10

[tests/ManualInspection/IncrementalLoopHarness/Program.cs:7–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/IncrementalLoopHarness/Program.cs#L7-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Point(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, int, double, double, string, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT |
| 소속 타입 | (최상위) |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| shot | int | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |
| raw | string | None | False /  |
| judge | string | None | True / "OK" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new($"C1/H1/S{shot}/B11",1,1,shot,11,shot*.01,0) {Source="MEASURED",Judge=judge,ErrorXUm=x,ErrorYUm=y, OriginalMeasurement=new(judge,x,y,raw,c.RecipeId,c.RunId,c.CoordinateSignature)} |
| 9 | assignment | 값을 대상에 대입합니다: Source="MEASURED" |
| 9 | assignment | 값을 대상에 대입합니다: Judge=judge |
| 9 | assignment | 값을 대상에 대입합니다: ErrorXUm=x |
| 9 | assignment | 값을 대상에 대입합니다: ErrorYUm=y |
| 10 | assignment | 값을 대상에 대입합니다: OriginalMeasurement=new(judge,x,y,raw,c.RecipeId,c.RunId,c.CoordinateSignature) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(judge,x,y,raw,c.RecipeId,c.RunId,c.CoordinateSignature) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Load` · L11–12

[tests/ManualInspection/IncrementalLoopHarness/Program.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/IncrementalLoopHarness/Program.cs#L11-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[], System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | (최상위) |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] | None | False /  |
| b | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 12 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 12 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 12 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(c,p,b,new(30,200,5),(_,_,_)=>new(true,"synthetic field only")) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(30,200,5) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(true,"synthetic field only") |
| 12 | local-declaration | 지역 변수를 선언합니다: var w=new CManualInspectionWorkspace(); |
| 12 | return | 호출자에게 값 또는 제어를 반환합니다: return w; |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: w=new CManualInspectionWorkspace() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Commit` · L13–14

[tests/ManualInspection/IncrementalLoopHarness/Program.cs:13–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/IncrementalLoopHarness/Program.cs#L13-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Commit(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string, bool) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | (최상위) |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| revision | string | None | False /  |
| allowManual | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 14 | new Exception | resolved | System.Exception.Exception(string?) |
| 14 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 14 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 14 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(allowManual) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Exception(string.Join(";",v.Errors)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(";",v.Errors) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(allowManual) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s,revision,"synthetic core-only write") |
| 14 | if | 조건에 따라 분기합니다: if (!v.Ok) |
| 14 | local-declaration | 지역 변수를 선언합니다: var v=w.ValidateCandidate(allowManual); |
| 14 | local-declaration | 지역 변수를 선언합니다: var s=w.CreateApplySnapshot(allowManual); |
| 14 | throw | 예외를 발생/전달합니다: throw new Exception(string.Join(";",v.Errors)); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: v=w.ValidateCandidate(allowManual) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: s=w.CreateApplySnapshot(allowManual) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Commit"]
 N0["L14 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/IncrementalLoopHarness/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
