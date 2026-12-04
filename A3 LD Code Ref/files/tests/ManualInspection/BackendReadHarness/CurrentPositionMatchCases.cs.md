# tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | f6ff367836b226b15d1022df7e3eabc575c44d6070b69577c9db60a2c49df927 |
| 파일 분류 | code |
| 원본 크기/행 | 2,762 bytes / 43 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/d596f2ff219bef87c16b.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 4–43 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunCurrentPositionMatchChecks | MethodDeclaration | L8–42 | System.Threading.Tasks.Task Program.RunCurrentPositionMatchChecks() |
| Target | LocalFunctionStatement | L10–10 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target(double, double, bool) |
| Match | LocalFunctionStatement | L11–12 | System.Collections.Generic.IReadOnlyList<string> Match(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double, double) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunCurrentPositionMatchChecks` · L8–42

[tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs:8–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs#L8-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.RunCurrentPositionMatchChecks() |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs:64:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Check | candidate | OverloadResolutionFailure |
| 15 | new Dictionary<string,ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary() |
| 15 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | True | candidate | OverloadResolutionFailure |
| 16 | Match(targets,1,2).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 16 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | True | candidate | OverloadResolutionFailure |
| 17 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Check | candidate | OverloadResolutionFailure |
| 22 | new Dictionary<string,ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary() |
| 22 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | True | candidate | OverloadResolutionFailure |
| 23 | Match(targets,.0005,-.0005).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 23 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | True | candidate | OverloadResolutionFailure |
| 24 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | True | candidate | OverloadResolutionFailure |
| 25 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Check | candidate | OverloadResolutionFailure |
| 30 | new Dictionary<string,ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary() |
| 30 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Check | candidate | OverloadResolutionFailure |
| 38 | new Dictionary<string,ST_REVIEW_PLAN_POINT> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Dictionary() |
| 38 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Match | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | matches.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 40 | matches.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | await | 비동기 완료를 기다립니다: await Check("native_position_match_uses_actual_review_targets_not_design_or_recent_error",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(1,2)}}; True(Match(targets,1,2).SequenceEqual(["P1"])); True(Mat |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_position_match_uses_actual_review_targets_not_design_or_recent_error",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(1,2)}}; True(Match(targets,1,2).SequenceEqual(["P1"])); True… |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(1,2)}} |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(1,2) |
| 15 | local-declaration | 지역 변수를 선언합니다: var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(1,2)}}; |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(1,2)}} |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,1,2).SequenceEqual(["P1"])) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,1,2).SequenceEqual(["P1"]) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,1,2) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,100,200).Count==0) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,100,200) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,0,0).Count==0) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,0,0) |
| 18 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 20 | await | 비동기 완료를 기다립니다: await Check("native_position_match_requires_both_axes_within_half_micrometre_and_never_falls_back_to_nearest",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(0,0)}}; True(Match(targets,.0005,-.0005).Seq |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_position_match_requires_both_axes_within_half_micrometre_and_never_falls_back_to_nearest",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(0,0)}}; True(Match(targets,.0005,-.0005)… |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(0,0)}} |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(0,0) |
| 22 | local-declaration | 지역 변수를 선언합니다: var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(0,0)}}; |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"P1",Target(0,0)}} |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,.0005,-.0005).SequenceEqual(["P1"])) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,.0005,-.0005).SequenceEqual(["P1"]) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,.0005,-.0005) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,.0005001,0).Count==0) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,.0005001,0) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,0,-.0005001).Count==0) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,0,-.0005001) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,100,200).Count==0) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,100,200) |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 28 | await | 비동기 완료를 기다립니다: await Check("native_position_match_excludes_disabled_targets_and_nonfinite_feedback_without_inventing_a_point",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"DISABLED",Target(1,2,false)},{"NAN",Target(double.NaN, |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_position_match_excludes_disabled_targets_and_nonfinite_feedback_without_inventing_a_point",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"DISABLED",Target(1,2,false)},{"NAN",Target(double.… |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"DISABLED",Target(1,2,false)},{"NAN",Target(double.NaN,2)}} |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(1,2,false) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(double.NaN,2) |
| 30 | local-declaration | 지역 변수를 선언합니다: var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"DISABLED",Target(1,2,false)},{"NAN",Target(double.NaN,2)}}; |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"DISABLED",Target(1,2,false)},{"NAN",Target(double.NaN,2)}} |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,1,2).Count==0) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,1,2) |
| 32 | foreach | 컬렉션 요소를 순회합니다: foreach (var value in new[]{double.NaN,double.PositiveInfinity,double.NegativeInfinity}) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,value,2).Count==0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,value,2) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Match(targets,1,value).Count==0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,1,value) |
| 34 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 36 | await | 비동기 완료를 기다립니다: await Check("native_position_match_preserves_all_ambiguous_matches_for_native_rejection_instead_of_picking_first",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"CELL1",Target(1,2)},{"CELL2",Target(1.0001,2) with{ |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_position_match_preserves_all_ambiguous_matches_for_native_rejection_instead_of_picking_first",()=> { var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"CELL1",Target(1,2)},{"CELL2",Target(1.0001,2) w… |
| 38 | assignment | 값을 대상에 대입합니다: CellNo=2 |
| 38 | assignment | 값을 대상에 대입합니다: ShotKey="S2" |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"CELL1",Target(1,2)},{"CELL2",Target(1.0001,2) with{CellNo=2,ShotKey="S2"}}} |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(1,2) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(1.0001,2) |
| 38 | local-declaration | 지역 변수를 선언합니다: var targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"CELL1",Target(1,2)},{"CELL2",Target(1.0001,2) with{CellNo=2,ShotKey="S2"}}}; |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: targets=new Dictionary<string,ST_REVIEW_PLAN_POINT>{{"CELL1",Target(1,2)},{"CELL2",Target(1.0001,2) with{CellNo=2,ShotKey="S2"}}} |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Match(targets,1,2) |
| 39 | local-declaration | 지역 변수를 선언합니다: var matches=Match(targets,1,2); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: matches=Match(targets,1,2) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(matches.Count==2&&matches.ToHashSet().SetEquals(["CELL1","CELL2"])) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matches.ToHashSet().SetEquals(["CELL1","CELL2"]) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: matches.ToHashSet() |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunCurrentPositionMatchChecks"]
 N0["L32 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Target` · L10–10

[tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Target(double, double, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs:64:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |
| use | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | new | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT.ST_REVIEW_PLAN_POINT(int, string, int, int, int, int, int, bool, double, double, double, double, double, double, Drilling.Common.Review.EN_REVIEW_POINT_STATE, string) · Drilling.Common/Review/CReviewManager.cs:4038 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1,"S1",1,1,1,1,1,use,100,200,x,y,0,0,EN_REVIEW_POINT_STATE.Ng,"NG") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Match` · L11–12

[tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs#L11-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Match(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, double, double) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs:64:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ST_REVIEW_PLAN_POINT> | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | typeof(CManualInspectionBackend).GetMethod("FindPositionTargets",System.Reflection.BindingFlags.Static&#124;System.Reflection.BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 12 | typeof(CManualInspectionBackend).GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("FindPositionTargets",System.Reflection.BindingFlags.Static&#124;System.Reflection.BindingFlags.NonPublic)!.Invoke(null,[targets,x,y]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: typeof(CManualInspectionBackend).GetMethod("FindPositionTargets",System.Reflection.BindingFlags.Static&#124;System.Reflection.BindingFlags.NonPublic) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BackendReadHarness/CurrentPositionMatchCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
