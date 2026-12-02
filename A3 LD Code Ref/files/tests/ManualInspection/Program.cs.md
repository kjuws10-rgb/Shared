# tests/ManualInspection/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 80caac6670de2bff58593ef5d9c2fe92e84477a7fa9c844616ca678c51974e5d |
| 파일 분류 | code |
| 원본 크기/행 | 56,478 bytes / 625 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/4af57190e3916d48efcd.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 6–625 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Results | FieldDeclaration | L8–8 | System.Collections.Generic.List<object> Program.Results |
| Failed | FieldDeclaration | L9–9 | int Program.Failed |
| Initial | FieldDeclaration | L10–10 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT Program.Initial |
| DefaultLimits | FieldDeclaration | L11–11 | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS Program.DefaultLimits |
| InsideField | FieldDeclaration | L12–12 | Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator Program.InsideField |
| Main | MethodDeclaration | L14–592 | int Program.Main(string[]) |
| Point | MethodDeclaration | L594–600 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Program.Point(int, double, double, string, int, int, int) |
| Key | MethodDeclaration | L601–601 | string Program.Key(int, int, int, int) |
| Measurement | MethodDeclaration | L602–602 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Program.Measurement(double?, double?, string, string) |
| Workspace | MethodDeclaration | L603–607 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Program.Workspace(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>?, System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, bool) |
| Apply | MethodDeclaration | L608–608 | void Program.Apply(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |
| Offset | MethodDeclaration | L609–609 | void Program.Offset(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, double, double) |
| Equal | MethodDeclaration | L610–610 | void Program.Equal(double, double) |
| True | MethodDeclaration | L611–611 | void Program.True(bool) |
| Throws | MethodDeclaration | L612–612 | void Program.Throws(System.Action) |
| Check | MethodDeclaration | L613–617 | void Program.Check(string, System.Action) |
| SourceInputs | MethodDeclaration | L618–624 | object[] Program.SourceInputs(string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Results` · L8–8

[tests/ManualInspection/Program.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.Results |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: Results = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Failed` · L9–9

[tests/ManualInspection/Program.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Failed |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Initial` · L10–10

[tests/ManualInspection/Program.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT Program.Initial |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.ST_MANUAL_CONTEXT(string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA_RECIPE", "QA_RUN", "REV_INITIAL", "QA_COORDINATES_V1") |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: Initial = new("QA_RECIPE", "QA_RUN", "REV_INITIAL", "QA_COORDINATES_V1") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `DefaultLimits` · L11–11

[tests/ManualInspection/Program.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS Program.DefaultLimits |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 11 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(30, 200, 5) |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: DefaultLimits = new(30, 200, 5) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `InsideField` · L12–12

[tests/ManualInspection/Program.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator Program.InsideField |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(true, "synthetic field accepted") |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: InsideField = (_, _, _) => new(true, "synthetic field accepted") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Main` · L14–592

[tests/ManualInspection/Program.cs:14–592](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L14-L592)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Main(string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | Check | candidate | OverloadResolutionFailure |
| 18 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 18 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 19 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 19 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 20 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 21 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 21 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Check | candidate | OverloadResolutionFailure |
| 23 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Throws | candidate | OverloadResolutionFailure |
| 23 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Check | candidate | OverloadResolutionFailure |
| 24 | Throws | candidate | OverloadResolutionFailure |
| 24 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Check | candidate | OverloadResolutionFailure |
| 25 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Throws | candidate | OverloadResolutionFailure |
| 25 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 25 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Check | candidate | OverloadResolutionFailure |
| 26 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Throws | candidate | OverloadResolutionFailure |
| 26 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 26 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Check | candidate | OverloadResolutionFailure |
| 27 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Throws | candidate | OverloadResolutionFailure |
| 27 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Check | candidate | OverloadResolutionFailure |
| 28 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Throws | candidate | OverloadResolutionFailure |
| 28 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 28 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Check | candidate | OverloadResolutionFailure |
| 29 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Throws | candidate | OverloadResolutionFailure |
| 29 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 29 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Check | candidate | OverloadResolutionFailure |
| 30 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Throws | candidate | OverloadResolutionFailure |
| 30 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 30 | Throws | candidate | OverloadResolutionFailure |
| 30 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 30 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 33 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 37 | Check | candidate | OverloadResolutionFailure |
| 37 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 38 | Check | candidate | OverloadResolutionFailure |
| 38 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 38 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 39 | Check | candidate | OverloadResolutionFailure |
| 41 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 41 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 41 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 42 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 44 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 44 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 47 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 47 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 50 | Check | candidate | OverloadResolutionFailure |
| 52 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 53 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 54 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 54 | True | candidate | OverloadResolutionFailure |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 57 | Check | candidate | OverloadResolutionFailure |
| 57 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Check | candidate | OverloadResolutionFailure |
| 58 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 58 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Throws | candidate | OverloadResolutionFailure |
| 58 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 58 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Check | candidate | OverloadResolutionFailure |
| 59 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Throws | candidate | OverloadResolutionFailure |
| 59 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Check | candidate | OverloadResolutionFailure |
| 60 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Throws | candidate | OverloadResolutionFailure |
| 60 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Check | candidate | OverloadResolutionFailure |
| 63 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 63 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | True | candidate | OverloadResolutionFailure |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | p.ExcludedMaskedKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | Check | candidate | OverloadResolutionFailure |
| 68 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | w.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 68 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 69 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | True | candidate | OverloadResolutionFailure |
| 69 | c.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, bool>) |
| 69 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Check | candidate | OverloadResolutionFailure |
| 73 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 73 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 73 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | True | candidate | OverloadResolutionFailure |
| 74 | w.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 76 | Check | candidate | OverloadResolutionFailure |
| 78 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 78 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 79 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 80 | w.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 80 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Check | candidate | OverloadResolutionFailure |
| 82 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 82 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 82 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 82 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Throws | candidate | OverloadResolutionFailure |
| 83 | Check | candidate | OverloadResolutionFailure |
| 83 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 83 | Throws | candidate | OverloadResolutionFailure |
| 84 | Check | candidate | OverloadResolutionFailure |
| 86 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Throws | candidate | OverloadResolutionFailure |
| 86 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 87 | Throws | candidate | OverloadResolutionFailure |
| 87 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 87 | Throws | candidate | OverloadResolutionFailure |
| 87 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 89 | Check | candidate | OverloadResolutionFailure |
| 89 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 89 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | True | candidate | OverloadResolutionFailure |
| 89 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 90 | Check | candidate | OverloadResolutionFailure |
| 90 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 90 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 91 | Check | candidate | OverloadResolutionFailure |
| 91 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 91 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 91 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 91 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | True | candidate | OverloadResolutionFailure |
| 91 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 92 | Check | candidate | OverloadResolutionFailure |
| 92 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 92 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 92 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 92 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | True | candidate | OverloadResolutionFailure |
| 92 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 93 | Check | candidate | OverloadResolutionFailure |
| 93 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 93 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | True | candidate | OverloadResolutionFailure |
| 93 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 94 | Check | candidate | OverloadResolutionFailure |
| 96 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | new List<string> | resolved | System.Collections.Generic.List<string>.List() |
| 97 | visited.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 97 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 98 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 99 | True | candidate | OverloadResolutionFailure |
| 99 | visited.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 99 | visited.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 101 | Check | candidate | OverloadResolutionFailure |
| 101 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 101 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 101 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 101 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 101 | True | candidate | OverloadResolutionFailure |
| 102 | Check | candidate | OverloadResolutionFailure |
| 104 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 104 | True | candidate | OverloadResolutionFailure |
| 104 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 106 | Check | candidate | OverloadResolutionFailure |
| 108 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 108 | True | candidate | OverloadResolutionFailure |
| 108 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 109 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 109 | True | candidate | OverloadResolutionFailure |
| 109 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 111 | Check | candidate | OverloadResolutionFailure |
| 113 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 113 | True | candidate | OverloadResolutionFailure |
| 113 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 114 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Check | candidate | OverloadResolutionFailure |
| 118 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 118 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 118 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 119 | True | candidate | OverloadResolutionFailure |
| 119 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 120 | True | candidate | OverloadResolutionFailure |
| 120 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 121 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | True | candidate | OverloadResolutionFailure |
| 121 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 123 | Check | candidate | OverloadResolutionFailure |
| 125 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 125 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 125 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 125 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 126 | Throws | candidate | OverloadResolutionFailure |
| 126 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 126 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Throws | candidate | OverloadResolutionFailure |
| 126 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 127 | Throws | candidate | OverloadResolutionFailure |
| 127 | w.UpdateContext | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UpdateContext(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:229 |
| 127 | Throws | candidate | OverloadResolutionFailure |
| 127 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 127 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Throws | candidate | OverloadResolutionFailure |
| 128 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 128 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 130 | Check | candidate | OverloadResolutionFailure |
| 132 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 132 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 132 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 133 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 133 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 134 | Throws | candidate | OverloadResolutionFailure |
| 134 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 134 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 136 | Check | candidate | OverloadResolutionFailure |
| 136 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 136 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 136 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 136 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 136 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 136 | Throws | candidate | OverloadResolutionFailure |
| 136 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 136 | True | candidate | OverloadResolutionFailure |
| 137 | Check | candidate | OverloadResolutionFailure |
| 139 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 139 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 139 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 140 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 140 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | m.MeasuredAt.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 141 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 141 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | True | candidate | OverloadResolutionFailure |
| 141 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 143 | Check | candidate | OverloadResolutionFailure |
| 145 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 145 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 145 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 146 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 146 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | True | candidate | OverloadResolutionFailure |
| 146 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 148 | Check | candidate | OverloadResolutionFailure |
| 150 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 150 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 150 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 151 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 151 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | True | candidate | OverloadResolutionFailure |
| 151 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 153 | Check | candidate | OverloadResolutionFailure |
| 155 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 155 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 155 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 156 | True | candidate | OverloadResolutionFailure |
| 156 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 157 | True | candidate | OverloadResolutionFailure |
| 157 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | Throws | candidate | OverloadResolutionFailure |
| 158 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 158 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | True | candidate | OverloadResolutionFailure |
| 158 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 158 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 158 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | Check | candidate | OverloadResolutionFailure |
| 160 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 160 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 160 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 160 | w.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1298 |
| 160 | True | candidate | OverloadResolutionFailure |
| 160 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | Check | candidate | OverloadResolutionFailure |
| 161 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 161 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 161 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 161 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | True | candidate | OverloadResolutionFailure |
| 161 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 162 | Check | candidate | OverloadResolutionFailure |
| 162 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 162 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 162 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 162 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 162 | True | candidate | OverloadResolutionFailure |
| 162 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 163 | Check | candidate | OverloadResolutionFailure |
| 163 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 163 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 163 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 163 | w.UpdateContext | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UpdateContext(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:229 |
| 163 | True | candidate | OverloadResolutionFailure |
| 163 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 164 | Check | candidate | OverloadResolutionFailure |
| 164 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 164 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 164 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 164 | Throws | candidate | OverloadResolutionFailure |
| 164 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 165 | Check | candidate | OverloadResolutionFailure |
| 165 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 165 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 165 | Throws | candidate | OverloadResolutionFailure |
| 165 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 166 | Check | candidate | OverloadResolutionFailure |
| 166 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 166 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | True | candidate | OverloadResolutionFailure |
| 166 | p.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 166 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | p.ExcludedMaskedKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 166 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | Check | candidate | OverloadResolutionFailure |
| 167 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 167 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 167 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 167 | Throws | candidate | OverloadResolutionFailure |
| 167 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 167 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 168 | Check | candidate | OverloadResolutionFailure |
| 170 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 170 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 170 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 170 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Throws | candidate | OverloadResolutionFailure |
| 171 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 171 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Throws | candidate | OverloadResolutionFailure |
| 171 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 171 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 172 | Throws | candidate | OverloadResolutionFailure |
| 172 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 172 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 174 | Check | candidate | OverloadResolutionFailure |
| 176 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 176 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 176 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 176 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 177 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 177 | True | candidate | OverloadResolutionFailure |
| 177 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 177 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | Check | candidate | OverloadResolutionFailure |
| 181 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 181 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 181 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 181 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 181 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 182 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 182 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 183 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 183 | True | candidate | OverloadResolutionFailure |
| 184 | True | candidate | OverloadResolutionFailure |
| 184 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 184 | True | candidate | OverloadResolutionFailure |
| 184 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 186 | Check | candidate | OverloadResolutionFailure |
| 188 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 188 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 188 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 189 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 189 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 189 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 189 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 189 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 190 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 190 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 191 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 191 | True | candidate | OverloadResolutionFailure |
| 193 | Check | candidate | OverloadResolutionFailure |
| 195 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 195 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 196 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 196 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 196 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 197 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 197 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 198 | True | candidate | OverloadResolutionFailure |
| 198 | c.Operation.CompletedKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 198 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | Throws | candidate | OverloadResolutionFailure |
| 199 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 199 | Throws | candidate | OverloadResolutionFailure |
| 199 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 199 | Throws | candidate | OverloadResolutionFailure |
| 199 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 201 | Check | candidate | OverloadResolutionFailure |
| 203 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 203 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 203 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 204 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 205 | Throws | candidate | OverloadResolutionFailure |
| 205 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 205 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 205 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 206 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | True | candidate | OverloadResolutionFailure |
| 207 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 207 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 207 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 207 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 208 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 208 | True | candidate | OverloadResolutionFailure |
| 210 | Check | candidate | OverloadResolutionFailure |
| 210 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 210 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 210 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 210 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 210 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 210 | True | candidate | OverloadResolutionFailure |
| 211 | Check | candidate | OverloadResolutionFailure |
| 213 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | CManualInspectionWorkspace.ComputeScatter | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SCATTER Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ComputeScatter(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1398 |
| 214 | True | candidate | OverloadResolutionFailure |
| 215 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 217 | Check | candidate | OverloadResolutionFailure |
| 219 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 219 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 219 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 220 | CManualInspectionWorkspace.ComputeScatter | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SCATTER Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ComputeScatter(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1398 |
| 220 | CManualInspectionWorkspace.ComputeScatter | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SCATTER Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ComputeScatter(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1398 |
| 221 | True | candidate | OverloadResolutionFailure |
| 221 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 221 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 223 | Check | candidate | OverloadResolutionFailure |
| 223 | CManualInspectionWorkspace.ComputeScatter | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SCATTER Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ComputeScatter(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1398 |
| 223 | True | candidate | OverloadResolutionFailure |
| 224 | Check | candidate | OverloadResolutionFailure |
| 226 | Enumerable.Range(0, 10_000).Select(i => Point(i % 625 + 1, cell: i / 625 + 1, head: i % 8 + 1)).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 226 | Enumerable.Range(0, 10_000).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<int, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 226 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 226 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 227 | CManualInspectionWorkspace.ComputeScatter | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SCATTER Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ComputeScatter(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1398 |
| 227 | True | candidate | OverloadResolutionFailure |
| 229 | Check | candidate | OverloadResolutionFailure |
| 231 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 231 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 232 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 232 | True | candidate | OverloadResolutionFailure |
| 232 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 234 | Check | candidate | OverloadResolutionFailure |
| 236 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 236 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 237 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 237 | True | candidate | OverloadResolutionFailure |
| 237 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 239 | Check | candidate | OverloadResolutionFailure |
| 239 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 239 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 239 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 239 | Throws | candidate | OverloadResolutionFailure |
| 239 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 240 | Check | candidate | OverloadResolutionFailure |
| 242 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 242 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 242 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 242 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 242 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 242 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 242 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 243 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 243 | fresh.RestoreSessionJson | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSessionJson(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1472 |
| 243 | w.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 244 | True | candidate | OverloadResolutionFailure |
| 244 | fresh.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 244 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 244 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 244 | True | candidate | OverloadResolutionFailure |
| 244 | fresh.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 244 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 244 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 244 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 245 | True | candidate | OverloadResolutionFailure |
| 246 | True | candidate | OverloadResolutionFailure |
| 246 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 248 | Check | candidate | OverloadResolutionFailure |
| 250 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 250 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 250 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 250 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 250 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 252 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 252 | fresh.RestoreSessionJson | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSessionJson(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1472 |
| 252 | w.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 253 | True | candidate | OverloadResolutionFailure |
| 253 | fresh.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 253 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 253 | True | candidate | OverloadResolutionFailure |
| 253 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 255 | Check | candidate | OverloadResolutionFailure |
| 257 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 257 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 257 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 258 | Throws | candidate | OverloadResolutionFailure |
| 258 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 259 | fresh.ActiveOffsets.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 259 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 259 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 260 | Throws | candidate | OverloadResolutionFailure |
| 260 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 262 | Check | candidate | OverloadResolutionFailure |
| 264 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 264 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 264 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 265 | fresh.Points.Select(p => p.Key == Key(1) ? p with { YMm = p.YMm + .001 } : p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 265 | fresh.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 265 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 266 | Throws | candidate | OverloadResolutionFailure |
| 266 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 267 | fresh.Points.Select(p => p.Key == Key(1) ? p with { Masked = true } : p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 267 | fresh.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 267 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 268 | Throws | candidate | OverloadResolutionFailure |
| 268 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 270 | Check | candidate | OverloadResolutionFailure |
| 272 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 272 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 272 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 273 | s.Points.Select(p => p.Key == Key(2) ? p with { OriginalMeasurement = null,ProxySource=p.ProxySource! with{ReferenceMeasurementToken=""} } : p).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>() |
| 273 | s.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>) |
| 273 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 274 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 274 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 275 | True | candidate | OverloadResolutionFailure |
| 275 | Throws | candidate | OverloadResolutionFailure |
| 275 | fresh.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 275 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 277 | Check | candidate | OverloadResolutionFailure |
| 279 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 279 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 279 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 279 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 279 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 279 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 279 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 279 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 280 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 280 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 281 | True | candidate | OverloadResolutionFailure |
| 281 | fresh.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 281 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 283 | Check | candidate | OverloadResolutionFailure |
| 285 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 285 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 285 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 285 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 285 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 286 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 286 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 286 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 287 | True | candidate | OverloadResolutionFailure |
| 288 | Throws | candidate | OverloadResolutionFailure |
| 288 | fresh.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 290 | Check | candidate | OverloadResolutionFailure |
| 292 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 292 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 292 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 292 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 293 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 294 | True | candidate | OverloadResolutionFailure |
| 295 | Throws | candidate | OverloadResolutionFailure |
| 295 | fresh.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 295 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 297 | Check | candidate | OverloadResolutionFailure |
| 299 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 299 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 299 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 300 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 300 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 300 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 300 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | Throws | candidate | OverloadResolutionFailure |
| 301 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 303 | Check | candidate | OverloadResolutionFailure |
| 305 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 305 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 305 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 305 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 305 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 307 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 307 | Throws | candidate | OverloadResolutionFailure |
| 307 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 309 | Check | candidate | OverloadResolutionFailure |
| 311 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 311 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 311 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 311 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 311 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 313 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 313 | Throws | candidate | OverloadResolutionFailure |
| 313 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 315 | Check | candidate | OverloadResolutionFailure |
| 317 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 317 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 317 | s.Revisions.Select(r => r with { ParentId = "MISSING_PARENT" }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>() |
| 317 | s.Revisions.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION, Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION>) |
| 318 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 318 | Throws | candidate | OverloadResolutionFailure |
| 318 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 320 | Check | candidate | OverloadResolutionFailure |
| 324 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 324 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 324 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 324 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 325 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 325 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 325 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 326 | Throws | candidate | OverloadResolutionFailure |
| 326 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 326 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 327 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 328 | True | candidate | OverloadResolutionFailure |
| 328 | end.Operation.RemainingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 328 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 331 | Check | candidate | OverloadResolutionFailure |
| 333 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 333 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 333 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 333 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 334 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 334 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 334 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 334 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 334 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 335 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 335 | True | candidate | OverloadResolutionFailure |
| 337 | Check | candidate | OverloadResolutionFailure |
| 339 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 339 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 339 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 339 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 340 | s.Candidate.Rows.Select(r => r with { Delta = new(5, -1), Final = new(5, -1) }).ToArray | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.ToArray<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 340 | s.Candidate.Rows.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Select<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW, Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>) |
| 340 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 340 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 341 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 341 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 341 | True | candidate | OverloadResolutionFailure |
| 341 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 343 | Check | candidate | OverloadResolutionFailure |
| 345 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 345 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 345 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 345 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 345 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 346 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 346 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 347 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 347 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 347 | m.MeasuredAt.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 348 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 348 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 348 | True | candidate | OverloadResolutionFailure |
| 348 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 350 | Check | candidate | OverloadResolutionFailure |
| 352 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 352 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 352 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 352 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 353 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 353 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 353 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 353 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 353 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 353 | True | candidate | OverloadResolutionFailure |
| 353 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 354 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 354 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 354 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 354 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 355 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 355 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 355 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 356 | True | candidate | OverloadResolutionFailure |
| 358 | Check | candidate | OverloadResolutionFailure |
| 360 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 360 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 360 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 361 | True | candidate | OverloadResolutionFailure |
| 361 | Throws | candidate | OverloadResolutionFailure |
| 361 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 362 | Throws | candidate | OverloadResolutionFailure |
| 362 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 362 | Throws | candidate | OverloadResolutionFailure |
| 362 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 362 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 363 | Throws | candidate | OverloadResolutionFailure |
| 363 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 365 | Check | candidate | OverloadResolutionFailure |
| 367 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 367 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 367 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 368 | Throws | candidate | OverloadResolutionFailure |
| 368 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 368 | Throws | candidate | OverloadResolutionFailure |
| 368 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 368 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 369 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 369 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 369 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 369 | True | candidate | OverloadResolutionFailure |
| 369 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 371 | Check | candidate | OverloadResolutionFailure |
| 373 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 373 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 374 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 374 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 374 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 374 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 374 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 374 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 374 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 375 | True | candidate | OverloadResolutionFailure |
| 375 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 375 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 375 | True | candidate | OverloadResolutionFailure |
| 375 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 376 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 376 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 376 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 376 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 377 | True | candidate | OverloadResolutionFailure |
| 377 | fresh.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 377 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 377 | True | candidate | OverloadResolutionFailure |
| 377 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 379 | Check | candidate | OverloadResolutionFailure |
| 381 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 382 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ST_MANUAL_PROXY(string, string, double?, double?, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, string, string, System.DateTimeOffset) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:37 |
| 382 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 382 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 383 | CManualInspectionWorkspace.ComputeScatter | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SCATTER Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ComputeScatter(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1398 |
| 383 | True | candidate | OverloadResolutionFailure |
| 385 | Check | candidate | OverloadResolutionFailure |
| 387 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 387 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 387 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 387 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 387 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 387 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 387 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 387 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 388 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 388 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 388 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 388 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 389 | True | candidate | OverloadResolutionFailure |
| 389 | history.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, bool>) |
| 389 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 390 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 390 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 390 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 391 | True | candidate | OverloadResolutionFailure |
| 391 | fresh.CaptureSession().History.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY, bool>) |
| 391 | fresh.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 393 | Check | candidate | OverloadResolutionFailure |
| 395 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 395 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 395 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 395 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 395 | True | candidate | OverloadResolutionFailure |
| 395 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 396 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 396 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 396 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 397 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 397 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 397 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 397 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 397 | w.Candidate!.Rows.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>() |
| 398 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 398 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 398 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 398 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 398 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 400 | Check | candidate | OverloadResolutionFailure |
| 402 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 402 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 402 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 402 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 402 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 403 | snapshot.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 403 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 403 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 404 | Throws | candidate | OverloadResolutionFailure |
| 404 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 404 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 404 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 404 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 406 | Check | candidate | OverloadResolutionFailure |
| 408 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 408 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 408 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 408 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 408 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 409 | snapshot.ValuesByPointKey.Where(pair => pair.Key != Key(2)).ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 409 | snapshot.ValuesByPointKey.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Where<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 409 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 410 | Throws | candidate | OverloadResolutionFailure |
| 410 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 410 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 412 | Check | candidate | OverloadResolutionFailure |
| 414 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 414 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 414 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 414 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 414 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 414 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 415 | snapshot.ValuesByPointKey.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.ToDictionary<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>, System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 415 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 416 | Throws | candidate | OverloadResolutionFailure |
| 416 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 416 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 418 | Check | candidate | OverloadResolutionFailure |
| 420 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 420 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 420 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 420 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 420 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 420 | True | candidate | OverloadResolutionFailure |
| 420 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 421 | Throws | candidate | OverloadResolutionFailure |
| 421 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 421 | True | candidate | OverloadResolutionFailure |
| 423 | Check | candidate | OverloadResolutionFailure |
| 425 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 425 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 425 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 425 | Math.Abs | resolved | double System.Math.Abs(double) |
| 426 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 426 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 426 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 426 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 426 | True | candidate | OverloadResolutionFailure |
| 426 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 427 | Throws | candidate | OverloadResolutionFailure |
| 427 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 427 | True | candidate | OverloadResolutionFailure |
| 429 | Check | candidate | OverloadResolutionFailure |
| 431 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 431 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 431 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 431 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 431 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 431 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 432 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 432 | True | candidate | OverloadResolutionFailure |
| 433 | Throws | candidate | OverloadResolutionFailure |
| 433 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 433 | True | candidate | OverloadResolutionFailure |
| 436 | Check | candidate | OverloadResolutionFailure |
| 438 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 438 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 438 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 438 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 438 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 438 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 439 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 439 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 439 | True | candidate | OverloadResolutionFailure |
| 439 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 439 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 440 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 440 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 440 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 440 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 440 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 440 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 442 | Check | candidate | OverloadResolutionFailure |
| 444 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 444 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 444 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 445 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 445 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 445 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 445 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 446 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 446 | True | candidate | OverloadResolutionFailure |
| 446 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 446 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 447 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 447 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 448 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 448 | True | candidate | OverloadResolutionFailure |
| 448 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 450 | Check | candidate | OverloadResolutionFailure |
| 452 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 452 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 452 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 452 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 452 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 452 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 453 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 453 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 453 | True | candidate | OverloadResolutionFailure |
| 453 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 453 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 454 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 454 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 454 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 454 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 455 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 455 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 455 | True | candidate | OverloadResolutionFailure |
| 455 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 457 | Check | candidate | OverloadResolutionFailure |
| 459 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 459 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 459 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 459 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 459 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 459 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 459 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 460 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 460 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 460 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 460 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 460 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 460 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 461 | True | candidate | OverloadResolutionFailure |
| 461 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 461 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 461 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 462 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 462 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 462 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 462 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 462 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 462 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 463 | True | candidate | OverloadResolutionFailure |
| 463 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 463 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 463 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 464 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 464 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 466 | Check | candidate | OverloadResolutionFailure |
| 468 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 468 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 468 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 468 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 468 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 468 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 469 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 469 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 469 | True | candidate | OverloadResolutionFailure |
| 469 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 469 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 470 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 470 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 471 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 471 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 471 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 471 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 471 | True | candidate | OverloadResolutionFailure |
| 472 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 472 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 472 | True | candidate | OverloadResolutionFailure |
| 472 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 472 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 472 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 473 | True | candidate | OverloadResolutionFailure |
| 473 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 473 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 473 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 473 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 475 | Check | candidate | OverloadResolutionFailure |
| 477 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 477 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 477 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 477 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 477 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 477 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 478 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 478 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 478 | True | candidate | OverloadResolutionFailure |
| 478 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 478 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 479 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 479 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 479 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 480 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 480 | fresh.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 480 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 480 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 482 | Check | candidate | OverloadResolutionFailure |
| 484 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 484 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 484 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 484 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 484 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 484 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 485 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 485 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 485 | True | candidate | OverloadResolutionFailure |
| 485 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 485 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 486 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 486 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 486 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 487 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 487 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 487 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 487 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 488 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 488 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 488 | True | candidate | OverloadResolutionFailure |
| 488 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 491 | Check | candidate | OverloadResolutionFailure |
| 493 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 493 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 493 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 493 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 494 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 494 | True | candidate | OverloadResolutionFailure |
| 494 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 494 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 495 | True | candidate | OverloadResolutionFailure |
| 495 | snapshot.ConsumedMeasurements.Keys.ToHashSet().SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 495 | snapshot.ConsumedMeasurements.Keys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 496 | True | candidate | OverloadResolutionFailure |
| 496 | snapshot.ConsumedMeasurements.Values.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 496 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 496 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 498 | Check | candidate | OverloadResolutionFailure |
| 500 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 500 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 500 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 500 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 500 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 500 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 501 | True | candidate | OverloadResolutionFailure |
| 501 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 501 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 502 | True | candidate | OverloadResolutionFailure |
| 502 | snapshot.ConsumedMeasurements.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 502 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 502 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 504 | Check | candidate | OverloadResolutionFailure |
| 506 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 506 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 506 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 506 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 506 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 507 | new Dictionary<string,string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary() |
| 507 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 508 | Throws | candidate | OverloadResolutionFailure |
| 508 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 508 | True | candidate | OverloadResolutionFailure |
| 508 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 510 | Check | candidate | OverloadResolutionFailure |
| 512 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 512 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 512 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 512 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 513 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 513 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 513 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 513 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 514 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 514 | True | candidate | OverloadResolutionFailure |
| 514 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 515 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 515 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 515 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 518 | Check | candidate | OverloadResolutionFailure |
| 520 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 520 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 520 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 521 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 521 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 521 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 521 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 521 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 522 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 522 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 522 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 522 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 522 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 522 | True | candidate | OverloadResolutionFailure |
| 522 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 522 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 523 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 523 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 523 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 523 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 523 | True | candidate | OverloadResolutionFailure |
| 523 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 524 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 524 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 524 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 524 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 524 | True | candidate | OverloadResolutionFailure |
| 524 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 524 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 524 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 526 | Check | candidate | OverloadResolutionFailure |
| 528 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 528 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 528 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 529 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 529 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 529 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 529 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 529 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 529 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 529 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 530 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 530 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 530 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 530 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 531 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 531 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 531 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 532 | fresh.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 532 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 532 | fresh.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 532 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 532 | True | candidate | OverloadResolutionFailure |
| 532 | fresh.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 533 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 533 | fresh.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 533 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 535 | Check | candidate | OverloadResolutionFailure |
| 537 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 537 | source.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 537 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 537 | source.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 537 | source.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 537 | source.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 538 | source.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 538 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 538 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 538 | source.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 538 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 538 | source.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 538 | source.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 538 | source.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 539 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 539 | w.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 539 | a.ConsumedMeasurements.Concat | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Concat<System.Collections.Generic.KeyValuePair<string, string>>(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 540 | True | candidate | OverloadResolutionFailure |
| 540 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 540 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 540 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 540 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 540 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 540 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 541 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 541 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 541 | True | candidate | OverloadResolutionFailure |
| 541 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 541 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 541 | w.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 541 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 542 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 542 | w.ResolveReferenceFinal | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ResolveReferenceFinal(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:689 |
| 542 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 544 | Check | candidate | OverloadResolutionFailure |
| 546 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 546 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 546 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 546 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 547 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 547 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 547 | Apply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 548 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 548 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 548 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 548 | True | candidate | OverloadResolutionFailure |
| 548 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 549 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 549 | True | candidate | OverloadResolutionFailure |
| 549 | next.ConsumedMeasurements.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 549 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 550 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 553 | Check | candidate | OverloadResolutionFailure |
| 555 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 555 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 555 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 555 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 555 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 555 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 556 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 556 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 557 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 557 | new Dictionary<string,ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary() |
| 558 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 558 | True | candidate | OverloadResolutionFailure |
| 558 | session.AppliedMeasurements.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 558 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 559 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 559 | fresh.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 560 | True | candidate | OverloadResolutionFailure |
| 560 | fresh.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 560 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 563 | Check | candidate | OverloadResolutionFailure |
| 565 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 565 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 566 | w.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 566 | new KeyValuePair<string,string> | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 566 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 567 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 568 | True | candidate | OverloadResolutionFailure |
| 568 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 568 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 571 | RunStateSequenceChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 572 | RunOffsetInitChecks | candidate | OverloadResolutionFailure |
| 573 | RunMeasurementWorkflowChecks | candidate | OverloadResolutionFailure |
| 574 | RunBulkHistoryChecks | candidate | OverloadResolutionFailure |
| 575 | RunReferenceValueChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 576 | RunRetryVisibilityChecks | candidate | OverloadResolutionFailure |
| 577 | RunFirstLoadStateChecks | candidate | OverloadResolutionFailure |
| 578 | RunInitRecoveryChecks | candidate | OverloadResolutionFailure |
| 579 | RunRepresentativeApplyChecks | candidate | OverloadResolutionFailure |
| 580 | RunCellCsvWorkflowChecks | candidate | OverloadResolutionFailure |
| 581 | RunReplacementWorkflowChecks | candidate | OverloadResolutionFailure |
| 582 | RunOffsetAccumulationChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 583 | RunPerformanceSafetyChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 584 | RunMultiCellBulkChecks | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 585 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 586 | SourceInputs | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 588 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 588 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 588 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 589 | File.WriteAllText | unresolved | None |
| 589 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, object[] sourceFiles, string scope>>(<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, object[] sourceFiles, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 589 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 590 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("load_copies_caller_collections", () => { var a = Point(1); var points = new[] { a }; var values = new Dictionary<string, ST_MANUAL_OFFSET> { [a.Key] = new(1, 2) }; var w = new CManualInspectionWorkspace(); w.Load(… |
| 18 | assignment | 값을 대상에 대입합니다: [a.Key] = new(1, 2) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET> { [a.Key] = new(1, 2) } |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 2) |
| 18 | local-declaration | 지역 변수를 선언합니다: var a = Point(1); |
| 18 | local-declaration | 지역 변수를 선언합니다: var points = new[] { a }; |
| 18 | local-declaration | 지역 변수를 선언합니다: var values = new Dictionary<string, ST_MANUAL_OFFSET> { [a.Key] = new(1, 2) }; |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: a = Point(1) |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: points = new[] { a } |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: values = new Dictionary<string, ST_MANUAL_OFFSET> { [a.Key] = new(1, 2) } |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(Initial, points, values, DefaultLimits, InsideField) |
| 19 | local-declaration | 지역 변수를 선언합니다: var w = new CManualInspectionWorkspace(); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: w = new CManualInspectionWorkspace() |
| 20 | assignment | 값을 대상에 대입합니다: points[0] = a with { ErrorXUm = 99 } |
| 20 | assignment | 값을 대상에 대입합니다: ErrorXUm = 99 |
| 20 | assignment | 값을 대상에 대입합니다: values[a.Key] = new(99, 99) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99, 99) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(w.GetPoint(a.Key).ErrorXUm!.Value, 3) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(a.Key) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key], 1, 2) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("duplicate_point_identity_rejected", () => { var p = Point(1); Throws(() => Workspace([p, p])); }) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Workspace([p, p])) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p, p]) |
| 23 | local-declaration | 지역 변수를 선언합니다: var p = Point(1); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: p = Point(1) |
| 24 | assignment | 값을 대상에 대입합니다: XMm = double.NaN |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("nonfinite_point_position_rejected", () => Throws(() => Workspace([Point(1) with { XMm = double.NaN }]))) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Workspace([Point(1) with { XMm = double.NaN }])) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1) with { XMm = double.NaN }]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("nonfinite_measurement_rejected", () => { var w = Workspace(); Throws(() => w.RecordMeasurement(Key(1), Measurement(double.PositiveInfinity, 1))); }) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(double.PositiveInfinity, 1))) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(double.PositiveInfinity, 1)) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(double.PositiveInfinity, 1) |
| 25 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unknown_judge_never_becomes_ok", () => { var w = Workspace(); Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1, "UNKNOWN"))); }) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1, "UNKNOWN"))) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1, "UNKNOWN")) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, "UNKNOWN") |
| 26 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 26 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 27 | assignment | 값을 대상에 대입합니다: RunId = "OTHER" |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("mismatched_measurement_run_rejected", () => { var w = Workspace(); Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1) with { RunId = "OTHER" })); }) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1) with { RunId = "OTHER" })) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1) with { RunId = "OTHER" }) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1) |
| 27 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 28 | assignment | 값을 대상에 대입합니다: CoordinateSignature = "OTHER" |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("mismatched_measurement_coordinates_rejected", () => { var w = Workspace(); Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1) with { CoordinateSignature = "OTHER" })); }) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1) with { CoordinateSignature = "OTHER" })) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1) with { CoordinateSignature = "OTHER" }) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1) |
| 28 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 29 | assignment | 값을 대상에 대입합니다: Masked = true |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("masked_measurement_rejected", () => { var w = Workspace([Point(1) with { Masked = true }]); Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1))); }) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1) with { Masked = true }]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1))) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1) |
| 29 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1) with { Masked = true }]); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1) with { Masked = true }]) |
| 30 | assignment | 값을 대상에 대입합니다: Masked = true |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("empty_or_all_masked_candidate_rejected", () => { var w = Workspace([Point(1) with { Masked = true }]); Throws(() => w.BuildDirectCandidate([])); Throws(() => w.BuildDirectCandidate([Key(1)])); }) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1) with { Masked = true }]) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BuildDirectCandidate([])) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([]) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BuildDirectCandidate([Key(1)])) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 30 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1) with { Masked = true }]); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1) with { Masked = true }]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("direct_candidate_is_base_plus_error", () => { var w = Workspace(values: new() { [Key(1)] = new(7, -8) }); var c = w.BuildDirectCandidate([Key(1)]); Offset(c.Rows[0].Base, 7, -8); Offset(c.Rows[0].Delta, 3, -2); Of… |
| 33 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(7, -8) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values: new() { [Key(1)] = new(7, -8) }) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(7, -8) } |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(7, -8) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 33 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(values: new() { [Key(1)] = new(7, -8) }); |
| 33 | local-declaration | 지역 변수를 선언합니다: var c = w.BuildDirectCandidate([Key(1)]); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace(values: new() { [Key(1)] = new(7, -8) }) |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: c = w.BuildDirectCandidate([Key(1)]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows[0].Base, 7, -8) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows[0].Delta, 3, -2) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows[0].Final, 10, -10) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("ng_direct_cannot_validate", () => { var w = Workspace([Point(1, judge: "NG")]); w.BuildDirectCandidate([Key(1)]); True(!w.ValidateCandidate(false).Ok); }) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, judge: "NG")]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, judge: "NG") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 37 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, judge: "NG")]); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, judge: "NG")]) |
| 38 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("original_measurement_missing_blocks_apply", () => { var w = Workspace([Point(1) with { OriginalMeasurement = null }]); w.BuildDirectCandidate([Key(1)]); True(!w.ValidateCandidate(false).Ok); }) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1) with { OriginalMeasurement = null }]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 38 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1) with { OriginalMeasurement = null }]); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1) with { OriginalMeasurement = null }]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_same_final_not_same_delta", () => { var w = Workspace(values: new() { [Key(1)] = new(3, -2), [Key(2)] = new(-4, 6) }); var original = w.GetPoint(Key(2)).OriginalMeasurement; var preview = w.PreviewReferenceCo… |
| 41 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(3, -2) |
| 41 | assignment | 값을 대상에 대입합니다: [Key(2)] = new(-4, 6) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(values: new() { [Key(1)] = new(3, -2), [Key(2)] = new(-4, 6) }) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(3, -2), [Key(2)] = new(-4, 6) } |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3, -2) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(-4, 6) |
| 41 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(values: new() { [Key(1)] = new(3, -2), [Key(2)] = new(-4, 6) }); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace(values: new() { [Key(1)] = new(3, -2), [Key(2)] = new(-4, 6) }) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 42 | local-declaration | 지역 변수를 선언합니다: var original = w.GetPoint(Key(2)).OriginalMeasurement; |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: original = w.GetPoint(Key(2)).OriginalMeasurement |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(1), Key(2)]) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(preview.Final, 6, -4) |
| 43 | local-declaration | 지역 변수를 선언합니다: var preview = w.PreviewReferenceCopy(Key(1), [Key(1), Key(2)]); |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: preview = w.PreviewReferenceCopy(Key(1), [Key(1), Key(2)]) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(preview, [Key(1), Key(2)], "QA representative copy") |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 44 | local-declaration | 지역 변수를 선언합니다: var c = w.ConfirmReferenceCopy(preview, [Key(1), Key(2)], "QA representative copy"); |
| 44 | local-declaration | 지역 변수를 선언합니다: var target = w.GetPoint(Key(2)); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: c = w.ConfirmReferenceCopy(preview, [Key(1), Key(2)], "QA representative copy") |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: target = w.GetPoint(Key(2)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(target.Judge == "OK" && target.Source == "MANUAL" && target.ProxySource!.ReferenceKey == Key(1)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(target.ErrorXUm!.Value, 3) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(target.ErrorYUm!.Value, -2) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(target.OriginalMeasurement == original) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows.Single(r => r.Key == Key(2)).Final, 6, -4) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single(r => r.Key == Key(2)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(c.Rows.Single(r => r.Key == Key(2)).Delta, 10, -10) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single(r => r.Key == Key(2)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_ng_preserves_error_original_and_blocks_validation", () => { var a = Point(1, x: 9, y: -1, judge: "NG"); var b = Point(2, judge: "ERROR"); var w = Workspace([a, b]); var original = b.OriginalMeasurement; var p… |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, x: 9, y: -1, judge: "NG") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2, judge: "ERROR") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a, b]) |
| 52 | local-declaration | 지역 변수를 선언합니다: var a = Point(1, x: 9, y: -1, judge: "NG"); |
| 52 | local-declaration | 지역 변수를 선언합니다: var b = Point(2, judge: "ERROR"); |
| 52 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([a, b]); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: a = Point(1, x: 9, y: -1, judge: "NG") |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: b = Point(2, judge: "ERROR") |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([a, b]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key, [b.Key]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [b.Key], "NG proxy review") |
| 53 | local-declaration | 지역 변수를 선언합니다: var original = b.OriginalMeasurement; |
| 53 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(a.Key, [b.Key]); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: original = b.OriginalMeasurement |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(a.Key, [b.Key]) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(b.Key) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(q.Judge == "NG" && q.OriginalMeasurement == original && q.OriginalMeasurement!.Judge == "ERROR") |
| 54 | local-declaration | 지역 변수를 선언합니다: var q = w.GetPoint(b.Key); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: q = w.GetPoint(b.Key) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(true).Ok) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("proxy_reference_keeps_frozen_root_final", () => { var w = Workspace(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenceCopy(p, [Key(2)], "QA"); var second=w.PreviewReferenceCopy(Key(2), [Key(3)… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2), [Key(3)]) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(second.Final,p.Final.XUm,p.Final.YUm) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(second.OriginReferenceKey==Key(1)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 57 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 57 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 57 | local-declaration | 지역 변수를 선언합니다: var second=w.PreviewReferenceCopy(Key(2), [Key(3)]); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: second=w.PreviewReferenceCopy(Key(2), [Key(3)]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_preview_rejects_changed_selection", () => { var w = Workspace(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); Throws(() => w.ConfirmReferenceCopy(p, [Key(3)], "QA")); }) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.ConfirmReferenceCopy(p, [Key(3)], "QA")) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(3)], "QA") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 58 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 58 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_preview_rejects_changed_measurement", () => { var w = Workspace(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.RecordMeasurement(Key(1), Measurement(2, 1, raw: "NEW_RAW")); Throws(() => w.ConfirmRefer… |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(2, 1, raw: "NEW_RAW")) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2, 1, raw: "NEW_RAW") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.ConfirmReferenceCopy(p, [Key(2)], "QA")) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 59 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 59 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_reason_required", () => { var w = Workspace(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); Throws(() => w.ConfirmReferenceCopy(p, [Key(2)], " ")); }) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.ConfirmReferenceCopy(p, [Key(2)], " ")) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], " ") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 60 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 60 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_excludes_masked_and_reference", () => { var w = Workspace([Point(1), Point(2), Point(3) with { Masked = true }]); var p = w.PreviewReferenceCopy(Key(1), [Key(1), Key(2), Key(3)]); True(p.Targets.Count == 1 &&… |
| 63 | assignment | 값을 대상에 대입합니다: Masked = true |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1), Point(2), Point(3) with { Masked = true }]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(1), Key(2), Key(3)]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 63 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1), Point(2), Point(3) with { Masked = true }]); |
| 63 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(1), Key(2), Key(3)]); |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1), Point(2), Point(3) with { Masked = true }]) |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(1), Key(2), Key(3)]) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Targets.Count == 1 && p.Targets[0].Key == Key(2) && p.ExcludedMaskedKeys.SequenceEqual([Key(3)])) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.ExcludedMaskedKeys.SequenceEqual([Key(3)]) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_keeps_unrelated_pending_candidate", () => { var w = Workspace(); w.BuildDirectCandidate([Key(3)]); var old = w.Candidate!.Rows.Single(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); var c = w.ConfirmRefe… |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(3)]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Single() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 68 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 68 | local-declaration | 지역 변수를 선언합니다: var old = w.Candidate!.Rows.Single(); |
| 68 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: old = w.Candidate!.Rows.Single() |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Rows.Count == 2 && c.Rows.Single(r => r.Key == Key(3)) == old) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Rows.Single(r => r.Key == Key(3)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 69 | local-declaration | 지역 변수를 선언합니다: var c = w.ConfirmReferenceCopy(p, [Key(2)], "QA"); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: c = w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_uses_existing_reference_candidate_final", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); True(p.Final == w.Candidate!.Rows.Single().Final); }) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 73 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 73 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Final == w.Candidate!.Rows.Single().Final) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Single() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_undo_restores_working_and_candidate", () => { var w = Workspace(); w.BuildDirectCandidate([Key(3)]); var old = w.Candidate; var point = w.GetPoint(Key(2)); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.… |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(3)]) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 78 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 78 | local-declaration | 지역 변수를 선언합니다: var old = w.Candidate; |
| 78 | local-declaration | 지역 변수를 선언합니다: var point = w.GetPoint(Key(2)); |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: old = w.Candidate |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: point = w.GetPoint(Key(2)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.CanUndoReferenceCopy) |
| 79 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UndoReferenceCopy() |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Candidate == old && w.GetPoint(Key(2)) == point && !w.CanUndoReferenceCopy) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_undo_rejects_new_measurement", () => { var w = Workspace(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenceCopy(p, [Key(2)], "QA"); w.RecordMeasurement(Key(2), Measurement(1, 1, raw: "NEW… |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2), Measurement(1, 1, raw: "NEW")) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, raw: "NEW") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(w.UndoReferenceCopy) |
| 82 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 82 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 83 | assignment | 값을 대상에 대입합니다: MaxDeltaUm = 31 |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_undo_rejects_changed_limits", () => { var w = Workspace(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenceCopy(p, [Key(2)], "QA"); w.SetLimits(DefaultLimits with { MaxDeltaUm = 31 }); Thr… |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { MaxDeltaUm = 31 }) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(w.UndoReferenceCopy) |
| 83 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 83 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("limits_zero_negative_nan_infinity_rejected", () => { var w = Workspace(); foreach (var x in new[] { 0d, -1d, double.NaN, double.PositiveInfinity }) Throws(() => w.SetLimits(DefaultLimits with { MaxDeltaUm = x }));… |
| 86 | assignment | 값을 대상에 대입합니다: MaxDeltaUm = x |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.SetLimits(DefaultLimits with { MaxDeltaUm = x })) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { MaxDeltaUm = x }) |
| 86 | foreach | 컬렉션 요소를 순회합니다: foreach (var x in new[] { 0d, -1d, double.NaN, double.PositiveInfinity }) |
| 86 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 87 | assignment | 값을 대상에 대입합니다: MaxTotalUm = 0 |
| 87 | assignment | 값을 대상에 대입합니다: FieldWidthMm = 0 |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.SetLimits(DefaultLimits with { MaxTotalUm = 0 })) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { MaxTotalUm = 0 }) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.SetLimits(DefaultLimits with { FieldWidthMm = 0 })) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { FieldWidthMm = 0 }) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("delta_limit_is_inclusive_at_boundary", () => { var w = Workspace([Point(1, 30, -30)]); w.BuildDirectCandidate([Key(1)]); True(w.ValidateCandidate(false).Ok); }) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 30, -30)]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 30, -30) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 89 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 30, -30)]); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 30, -30)]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("delta_above_limit_rejected", () => { var w = Workspace([Point(1, 30.000001, 0)]); w.BuildDirectCandidate([Key(1)]); True(!w.ValidateCandidate(false).Ok); }) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 30.000001, 0)]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 30.000001, 0) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 90 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 30.000001, 0)]); |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 30.000001, 0)]) |
| 91 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(190, 0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("total_limit_is_inclusive_at_boundary", () => { var w = Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190, 0) }); w.BuildDirectCandidate([Key(1)]); True(w.ValidateCandidate(false).Ok); }) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190, 0) }) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 10, 0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(190, 0) } |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(190, 0) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 91 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190, 0) }); |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190, 0) }) |
| 92 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(190.000001, 0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("total_above_limit_rejected", () => { var w = Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190.000001, 0) }); w.BuildDirectCandidate([Key(1)]); True(!w.ValidateCandidate(false).Ok); }) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190.000001, 0) }) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 10, 0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(190.000001, 0) } |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(190.000001, 0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 92 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190.000001, 0) }); |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 10, 0)], new() { [Key(1)] = new(190.000001, 0) }) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("field_evaluator_required", () => { var w = Workspace(evaluator: null, omitEvaluator: true); w.BuildDirectCandidate([Key(1)]); True(!w.ValidateCandidate(false).Ok); }) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(evaluator: null, omitEvaluator: true) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 93 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(evaluator: null, omitEvaluator: true); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace(evaluator: null, omitEvaluator: true) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("field_checked_for_unselected_and_sibling_points", () => { var p = Point(1); var sibling = Point(1, beam: 1); var other = Point(2); var visited = new List<string>(); ManualInspectionFieldEvaluator evaluator = (poin… |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, beam: 1) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<string>() |
| 96 | local-declaration | 지역 변수를 선언합니다: var p = Point(1); |
| 96 | local-declaration | 지역 변수를 선언합니다: var sibling = Point(1, beam: 1); |
| 96 | local-declaration | 지역 변수를 선언합니다: var other = Point(2); |
| 96 | local-declaration | 지역 변수를 선언합니다: var visited = new List<string>(); |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: p = Point(1) |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: sibling = Point(1, beam: 1) |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: other = Point(2) |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: visited = new List<string>() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visited.Add(point.Key) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.Key != sibling.Key, "synthetic sibling outside field") |
| 97 | local-declaration | 지역 변수를 선언합니다: ManualInspectionFieldEvaluator evaluator = (point, final, _) => { visited.Add(point.Key); return new(point.Key != sibling.Key, "synthetic sibling outside field"); }; |
| 97 | return | 호출자에게 값 또는 제어를 반환합니다: return new(point.Key != sibling.Key, "synthetic sibling outside field"); |
| 97 | variable-initializer | 변수의 초기값을 지정합니다: evaluator = (point, final, _) => { visited.Add(point.Key); return new(point.Key != sibling.Key, "synthetic sibling outside field"); } |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([p, sibling, other], evaluator: evaluator) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([p.Key]) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 98 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([p, sibling, other], evaluator: evaluator); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([p, sibling, other], evaluator: evaluator) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(visited.ToHashSet().SetEquals(new[] { p.Key, sibling.Key, other.Key })) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visited.ToHashSet().SetEquals(new[] { p.Key, sibling.Key, other.Key }) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: visited.ToHashSet() |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("field_evaluator_exception_blocks_not_crashes", () => { var w = Workspace(evaluator: (_, _, _) => throw new InvalidOperationException("synthetic converter error")); w.BuildDirectCandidate([Key(1)]); var v = w.Valid… |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(evaluator: (_, _, _) => throw new InvalidOperationException("synthetic converter error")) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("synthetic converter error") |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!v.Ok && v.Errors.Count > 0) |
| 101 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(evaluator: (_, _, _) => throw new InvalidOperationException("synthetic converter error")); |
| 101 | local-declaration | 지역 변수를 선언합니다: var v = w.ValidateCandidate(false); |
| 101 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("synthetic converter error") |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace(evaluator: (_, _, _) => throw new InvalidOperationException("synthetic converter error")) |
| 101 | variable-initializer | 변수의 초기값을 지정합니다: v = w.ValidateCandidate(false) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_shot_different_beam_final_conflict_rejected", () => { var a = Point(1, 3, 0); var b = Point(1, 4, 0, beam: 1); var w = Workspace([a, b]); w.BuildDirectCandidate([a.Key, b.Key]); True(!w.ValidateCandidate(fals… |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 4, 0, beam: 1) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a, b]) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key, b.Key]) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 104 | local-declaration | 지역 변수를 선언합니다: var a = Point(1, 3, 0); |
| 104 | local-declaration | 지역 변수를 선언합니다: var b = Point(1, 4, 0, beam: 1); |
| 104 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([a, b]); |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: a = Point(1, 3, 0) |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: b = Point(1, 4, 0, beam: 1) |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([a, b]) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_shot_same_final_collapses_to_one_csv_key", () => { var a = Point(1); var b = Point(1, beam: 1); var w = Workspace([a, b]); w.BuildDirectCandidate([a.Key, b.Key]); True(w.ValidateCandidate(false).Ok); var s = … |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, beam: 1) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a, b]) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key, b.Key]) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 108 | local-declaration | 지역 변수를 선언합니다: var a = Point(1); |
| 108 | local-declaration | 지역 변수를 선언합니다: var b = Point(1, beam: 1); |
| 108 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([a, b]); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: a = Point(1) |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: b = Point(1, beam: 1) |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([a, b]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(s.ValuesByOffsetKey.Count == 1) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(s) |
| 109 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateApplySnapshot(false); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateApplySnapshot(false) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("apply_updates_unselected_beam_sibling_base", () => { var a = Point(1); var b = Point(1, beam: 1); var w = Workspace([a, b]); w.BuildDirectCandidate([a.Key]); True(w.ValidateCandidate(false).Ok); Apply(w, "REV_APPL… |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, beam: 1) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a, b]) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 113 | local-declaration | 지역 변수를 선언합니다: var a = Point(1); |
| 113 | local-declaration | 지역 변수를 선언합니다: var b = Point(1, beam: 1); |
| 113 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([a, b]); |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: a = Point(1) |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: b = Point(1, beam: 1) |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([a, b]) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV_APPLIED") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key], 3, -2) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[b.Key], 3, -2) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("snapshot_reservation_preserves_active_until_commit", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); var s = w.CreateApplySnapshot(false); True(w.IsBusy && w.Context!.Rev… |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 118 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 118 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateApplySnapshot(false); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateApplySnapshot(false) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.IsBusy && w.Context!.RevisionId == Initial.RevisionId && w.Revisions.Count == 1) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 0, 0) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(s) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy && w.Revisions.Count == 1 && w.Context!.RevisionId == Initial.RevisionId) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 0, 0) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("pending_file_write_blocks_all_mutators", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); var s = w.CreateApplySnapshot(false); Throws(() => w.RecordMeasurement(Key(1), Me… |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 125 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 125 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateApplySnapshot(false); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateApplySnapshot(false) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1))) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1)) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.SetLimits(DefaultLimits)) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.UpdateContext(Initial)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UpdateContext(Initial) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BuildDirectCandidate([Key(2)])) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move, [Key(1)])) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move, [Key(1)]) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(s) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("tampered_snapshot_rejected_and_original_can_abort", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); var s = w.CreateApplySnapshot(false); var wrong = s with { ValuesByOff… |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 132 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 132 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateApplySnapshot(false); |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateApplySnapshot(false) |
| 133 | assignment | 값을 대상에 대입합니다: ValuesByOffsetKey = new Dictionary<string, ST_MANUAL_OFFSET> { ["C1/S1"] = new(99, 99) } |
| 133 | assignment | 값을 대상에 대입합니다: ["C1/S1"] = new(99, 99) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET> { ["C1/S1"] = new(99, 99) } |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99, 99) |
| 133 | local-declaration | 지역 변수를 선언합니다: var wrong = s with { ValuesByOffsetKey = new Dictionary<string, ST_MANUAL_OFFSET> { ["C1/S1"] = new(99, 99) } }; |
| 133 | variable-initializer | 변수의 초기값을 지정합니다: wrong = s with { ValuesByOffsetKey = new Dictionary<string, ST_MANUAL_OFFSET> { ["C1/S1"] = new(99, 99) } } |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CommitApplied(wrong, "REV_BAD", "QA tamper")) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(wrong, "REV_BAD", "QA tamper") |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 0, 0) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(s) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("applied_candidate_cannot_be_applied_twice", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); var s = w.CreateApplySnapshot(false); w.CommitApplied(s, "REV1", "QA"); Throws… |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s, "REV1", "QA") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CommitApplied(s, "REV2", "QA")) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s, "REV2", "QA") |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Revisions.Count == 2) |
| 136 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 136 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateApplySnapshot(false); |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateApplySnapshot(false) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_raw_timestamp_attempt_change_does_not_reset_ledger", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); Apply(w, "REV1"); var m = w.GetPoint(Key(1)).OriginalMeasurement… |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 139 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 139 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 140 | assignment | 값을 대상에 대입합니다: MeasuredAt = m.MeasuredAt.AddMinutes(1) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), m with { MeasuredAt = m.MeasuredAt.AddMinutes(1) }) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: m.MeasuredAt.AddMinutes(1) |
| 140 | local-declaration | 지역 변수를 선언합니다: var m = w.GetPoint(Key(1)).OriginalMeasurement!; |
| 140 | variable-initializer | 변수의 초기값을 지정합니다: m = w.GetPoint(Key(1)).OriginalMeasurement! |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_run_reload_retains_duplicate_ledger", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); Apply(w, "REV1"); w.Load(w.Context!, w.Points, w.ActiveOffsets, DefaultLimits, … |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 145 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(w.Context!, w.Points, w.ActiveOffsets, DefaultLimits, InsideField) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("new_raw_can_be_applied_again", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); Apply(w, "REV1"); w.RecordMeasurement(Key(1), Measurement(.5, -.5, raw: "NEW_POST_PROCESS_R… |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 150 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 150 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(.5, -.5, raw: "NEW_POST_PROCESS_RAW")) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5, -.5, raw: "NEW_POST_PROCESS_RAW") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("rollback_writes_new_revision_without_deleting_history", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); Apply(w, "REV1"); var s = w.CreateRestorePreviousSnapshot(); True(… |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 155 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 155 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(s.RestoreTargetRevisionId == Initial.RevisionId) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(s, "REV_RESTORE", "QA rollback") |
| 156 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateRestorePreviousSnapshot(); |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateRestorePreviousSnapshot() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Context!.RevisionId == "REV_RESTORE" && w.Revisions.Count == 3 && w.Revisions[^1].ParentId == "REV1") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 0, 0) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildDirectCandidate([Key(1)])) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(Key(1)).HasFiniteError&&w.GetPoint(Key(1)).OriginalMeasurement is not null) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("rollback_write_failure_preserves_current", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); Apply(w, "REV1"); var s = w.CreateRestorePreviousSnapshot(); w.AbortRestore(s);… |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortRestore(s) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Context!.RevisionId == "REV1" && !w.IsBusy && w.Revisions.Count == 2) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 3, -2) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 160 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 160 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateRestorePreviousSnapshot(); |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateRestorePreviousSnapshot() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("new_measurement_invalidates_old_candidate", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); w.RecordMeasurement(Key(1), Measurement(1, 1, raw: "NEW")); True(!w.ValidateCa… |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1, raw: "NEW")) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, raw: "NEW") |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 161 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 162 | assignment | 값을 대상에 대입합니다: MaxDeltaUm = 40 |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("limits_change_invalidates_candidate", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); w.SetLimits(DefaultLimits with { MaxDeltaUm = 40 }); True(!w.ValidateCandidate(false… |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { MaxDeltaUm = 40 }) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 162 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 162 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 163 | assignment | 값을 대상에 대입합니다: CoordinateSignature = "NEW_COORD" |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("coordinate_signature_change_invalidates_candidate", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); w.UpdateContext(Initial with { CoordinateSignature = "NEW_COORD" }); T… |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UpdateContext(Initial with { CoordinateSignature = "NEW_COORD" }) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 163 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 163 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 164 | assignment | 값을 대상에 대입합니다: LineageValid = false |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("read_only_lineage_blocks_candidate", () => { var w = new CManualInspectionWorkspace(); var p = Point(1); w.Load(Initial with { LineageValid = false }, [p], new Dictionary<string, ST_MANUAL_OFFSET>(), DefaultLimits… |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(Initial with { LineageValid = false }, [p], new Dictionary<string, ST_MANUAL_OFFSET>(), DefaultLimits, InsideField) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>() |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BuildDirectCandidate([p.Key])) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([p.Key]) |
| 164 | local-declaration | 지역 변수를 선언합니다: var w = new CManualInspectionWorkspace(); |
| 164 | local-declaration | 지역 변수를 선언합니다: var p = Point(1); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: w = new CManualInspectionWorkspace() |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: p = Point(1) |
| 165 | assignment | 값을 대상에 대입합니다: MaxTotalUm = 201 |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operation_preview_rejects_stale_settings", () => { var w = Workspace(); var p = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]); w.SetLimits(DefaultLimits with { MaxTotalUm = 201 }); Throws(() =… |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { MaxTotalUm = 201 }) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BeginOperation(p)) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(p) |
| 165 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 165 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]); |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 165 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]) |
| 166 | assignment | 값을 대상에 대입합니다: Masked = true |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("masked_operation_targets_excluded", () => { var w = Workspace([Point(1), Point(2) with { Masked = true }]); var p = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)]); True(p.Keys.SequenceE… |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1), Point(2) with { Masked = true }]) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)]) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(p.Keys.SequenceEqual([Key(1)]) && p.ExcludedMaskedKeys.SequenceEqual([Key(2)])) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Keys.SequenceEqual([Key(1)]) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.ExcludedMaskedKeys.SequenceEqual([Key(2)]) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 166 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1), Point(2) with { Masked = true }]); |
| 166 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)]); |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1), Point(2) with { Masked = true }]) |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)]) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("old_measurement_cannot_count_as_fresh_completion", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); Throws(() => w.MarkOperationPointCompl… |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.MarkOperationPointCompleted(op.Id, Key(1))) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(1)) |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 167 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 167 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); |
| 167 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 167 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("late_or_unrelated_result_rejected", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); Throws(() => w.RecordMeasurement(Key(2), Measurement(… |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 170 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 170 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(2), Measurement(1, 1), op.Id)) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2), Measurement(1, 1), op.Id) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1), "OTHER_OP")) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1), "OTHER_OP") |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Stopped) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RecordMeasurement(Key(1), Measurement(1, 1), op.Id)) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1), op.Id) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("move_only_does_not_modify_measurement", () => { var w = Workspace(); var before = w.GetPoint(Key(1)); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move, [Key(1)])); w.MarkOperationPointCom… |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move, [Key(1)])) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move, [Key(1)]) |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 176 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 176 | local-declaration | 지역 변수를 선언합니다: var before = w.GetPoint(Key(1)); |
| 176 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move, [Key(1)])); |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: before = w.GetPoint(Key(1)) |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move, [Key(1)])) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(1)) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1)) == before && !c.AutoCorrectionAllowed && !w.HasIncompleteMeasurements) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 177 | local-declaration | 지역 변수를 선언합니다: var c = w.CompleteOperation(op.Id); |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: c = w.CompleteOperation(op.Id) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("automatic_correction_requires_all_new_direct_ok", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); foreach (var key in op.Ke… |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)]) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 181 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 181 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(key, Measurement(1, -1, raw: "FRESH-" + key), op.Id) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, -1, raw: "FRESH-" + key) |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, key) |
| 182 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in op.Keys) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.AutoCorrectionAllowed && c.Operation.State == EN_MANUAL_OPERATION_STATE.Completed) |
| 183 | local-declaration | 지역 변수를 선언합니다: var c = w.CompleteOperation(op.Id); |
| 183 | variable-initializer | 변수의 초기값을 지정합니다: c = w.CompleteOperation(op.Id) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Context!.RevisionId == Initial.RevisionId) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate(op.Keys) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("ng_during_automatic_measurement_blocks_only_correction", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); w.RecordMeasuremen… |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)]) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 188 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 188 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 188 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1, raw: "NEW1"), op.Id) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, raw: "NEW1") |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(1)) |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2), Measurement(8, 0, "NG", "NEW2"), op.Id) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(8, 0, "NG", "NEW2") |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(2)) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.AutoCorrectionAllowed && c.Operation.State == EN_MANUAL_OPERATION_STATE.CorrectionBlocked && w.Context!.RevisionId == Initial.RevisionId) |
| 191 | local-declaration | 지역 변수를 선언합니다: var c = w.CompleteOperation(op.Id); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: c = w.CompleteOperation(op.Id) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("stopped_operation_blocks_existing_validated_candidate", () => { var w = Workspace(); w.BuildDirectCandidate([Key(3)]); w.ValidateCandidate(false); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_K… |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(3)]) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 195 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)]) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 196 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1, raw: "NEW1"), op.Id) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, raw: "NEW1") |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(1)) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Stopped) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.AutoCorrectionAllowed && w.HasIncompleteMeasurements && c.Operation.CompletedKeys.SequenceEqual([Key(1)])) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Operation.CompletedKeys.SequenceEqual([Key(1)]) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 198 | local-declaration | 지역 변수를 선언합니다: var c = w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Stopped); |
| 198 | variable-initializer | 변수의 초기값을 지정합니다: c = w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Stopped) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.ValidateCandidate(false)) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CreateApplySnapshot(false)) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.Load(w.Context!, w.Points, w.ActiveOffsets, DefaultLimits, InsideField)) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(w.Context!, w.Points, w.ActiveOffsets, DefaultLimits, InsideField) |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_preview_does_not_clear_pending_and_retry_is_measure_only", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); w.Complete… |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)]) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 203 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 203 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 203 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Error, "synthetic timeout") |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)], true)) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)], true) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)], true) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.HasIncompleteMeasurements) |
| 206 | local-declaration | 지역 변수를 선언합니다: var preview = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)], true); |
| 206 | variable-initializer | 변수의 초기값을 지정합니다: preview = w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)], true) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(preview) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(key, Measurement(1, 1, raw: "RETRY-" + key), retry.Id) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, raw: "RETRY-" + key) |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(retry.Id, key) |
| 207 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in retry.Keys) |
| 207 | local-declaration | 지역 변수를 선언합니다: var retry = w.BeginOperation(preview); |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: retry = w.BeginOperation(preview) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(retry.Id) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!c.AutoCorrectionAllowed && !w.HasIncompleteMeasurements && w.Context!.RevisionId == Initial.RevisionId) |
| 208 | local-declaration | 지역 변수를 선언합니다: var c = w.CompleteOperation(retry.Id); |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: c = w.CompleteOperation(retry.Id) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("premature_complete_becomes_error", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])); var c = w.CompleteOperation(op.Id); True(c.Opera… |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)]) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(c.Operation.State == EN_MANUAL_OPERATION_STATE.Error && !c.AutoCorrectionAllowed && w.HasIncompleteMeasurements) |
| 210 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 210 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])); |
| 210 | local-declaration | 지역 변수를 선언합니다: var c = w.CompleteOperation(op.Id); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])) |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: c = w.CompleteOperation(op.Id) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scatter_population_sigma_exclusions_and_origin", () => { var ps = new[] { Point(1, 1, 3), Point(2, 3, 7), Point(3, judge: "ERROR"), Point(4, judge: "UNMEASURED"), Point(5) with { Masked = true }, Point(6) with { E… |
| 213 | assignment | 값을 대상에 대입합니다: Masked = true |
| 213 | assignment | 값을 대상에 대입합니다: ErrorXUm = double.NaN |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 1, 3) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2, 3, 7) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3, judge: "ERROR") |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(4, judge: "UNMEASURED") |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(5) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(6) |
| 213 | local-declaration | 지역 변수를 선언합니다: var ps = new[] { Point(1, 1, 3), Point(2, 3, 7), Point(3, judge: "ERROR"), Point(4, judge: "UNMEASURED"), Point(5) with { Masked = true }, Point(6) with { ErrorXUm = double.NaN } }; |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: ps = new[] { Point(1, 1, 3), Point(2, 3, 7), Point(3, judge: "ERROR"), Point(4, judge: "UNMEASURED"), Point(5) with { Masked = true }, Point(6) with { ErrorXUm = double.NaN } } |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionWorkspace.ComputeScatter(ps) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(m.Total == 6 && m.Count == 2 && m.ExcludedError == 1 && m.ExcludedUnmeasured == 1 && m.ExcludedMasked == 1 && m.ExcludedInvalid == 1) |
| 214 | local-declaration | 지역 변수를 선언합니다: var m = CManualInspectionWorkspace.ComputeScatter(ps); |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: m = CManualInspectionWorkspace.ComputeScatter(ps) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(m.MeanXUm!.Value, 2) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(m.MeanYUm!.Value, 5) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(m.SigmaXUm!.Value, 1) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(m.SigmaYUm!.Value, 2) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(m.MaxVectorUm!.Value, Math.Sqrt(58)) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(58) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scatter_original_and_working_proxy_distinct", () => { var w = Workspace([Point(1, 3, -2), Point(2, 1, 1)]); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenceCopy(p, [Key(2)], "QA"); var working … |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 3, -2), Point(2, 1, 1)]) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, -2) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2, 1, 1) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 219 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 3, -2), Point(2, 1, 1)]); |
| 219 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 3, -2), Point(2, 1, 1)]) |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionWorkspace.ComputeScatter(w.Points) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionWorkspace.ComputeScatter(w.Points, true) |
| 220 | local-declaration | 지역 변수를 선언합니다: var working = CManualInspectionWorkspace.ComputeScatter(w.Points); |
| 220 | local-declaration | 지역 변수를 선언합니다: var original = CManualInspectionWorkspace.ComputeScatter(w.Points, true); |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: working = CManualInspectionWorkspace.ComputeScatter(w.Points) |
| 220 | variable-initializer | 변수의 초기값을 지정합니다: original = CManualInspectionWorkspace.ComputeScatter(w.Points, true) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(working.ProxyCount == 1 && original.ProxyCount == 0) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(working.MeanXUm!.Value, 3) |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(original.MeanXUm!.Value, 2) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("scatter_empty_does_not_invent_zero_measurement", () => { var m = CManualInspectionWorkspace.ComputeScatter([]); True(m.Count == 0 && m.MeanXUm is null && m.SigmaXUm is null && m.MaxVectorUm is null); }) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionWorkspace.ComputeScatter([]) |
| 223 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(m.Count == 0 && m.MeanXUm is null && m.SigmaXUm is null && m.MaxVectorUm is null) |
| 223 | local-declaration | 지역 변수를 선언합니다: var m = CManualInspectionWorkspace.ComputeScatter([]); |
| 223 | variable-initializer | 변수의 초기값을 지정합니다: m = CManualInspectionWorkspace.ComputeScatter([]) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("ten_thousand_points_no_implicit_record_limit", () => { var points = Enumerable.Range(0, 10_000).Select(i => Point(i % 625 + 1, cell: i / 625 + 1, head: i % 8 + 1)).ToArray(); var w = Workspace(points); var m = CMa… |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, 10_000).Select(i => Point(i % 625 + 1, cell: i / 625 + 1, head: i % 8 + 1)).ToArray() |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, 10_000).Select(i => Point(i % 625 + 1, cell: i / 625 + 1, head: i % 8 + 1)) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, 10_000) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(i % 625 + 1, cell: i / 625 + 1, head: i % 8 + 1) |
| 226 | local-declaration | 지역 변수를 선언합니다: var points = Enumerable.Range(0, 10_000).Select(i => Point(i % 625 + 1, cell: i / 625 + 1, head: i % 8 + 1)).ToArray(); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: points = Enumerable.Range(0, 10_000).Select(i => Point(i % 625 + 1, cell: i / 625 + 1, head: i % 8 + 1)).ToArray() |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace(points) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionWorkspace.ComputeScatter(w.Points) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Points.Count == 10_000 && m.Count == 10_000) |
| 227 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(points); |
| 227 | local-declaration | 지역 변수를 선언합니다: var m = CManualInspectionWorkspace.ComputeScatter(w.Points); |
| 227 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace(points) |
| 227 | variable-initializer | 변수의 초기값을 지정합니다: m = CManualInspectionWorkspace.ComputeScatter(w.Points) |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("direct_working_error_must_match_original_raw_conversion", () => { var original = Point(1); var w = Workspace([original with { ErrorXUm = 4, ErrorYUm = -1 }]); w.BuildDirectCandidate([original.Key]); True(!w.Valida… |
| 231 | assignment | 값을 대상에 대입합니다: ErrorXUm = 4 |
| 231 | assignment | 값을 대상에 대입합니다: ErrorYUm = -1 |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([original with { ErrorXUm = 4, ErrorYUm = -1 }]) |
| 231 | local-declaration | 지역 변수를 선언합니다: var original = Point(1); |
| 231 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([original with { ErrorXUm = 4, ErrorYUm = -1 }]); |
| 231 | variable-initializer | 변수의 초기값을 지정합니다: original = Point(1) |
| 231 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([original with { ErrorXUm = 4, ErrorYUm = -1 }]) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([original.Key]) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 232 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("direct_working_ok_cannot_override_original_ng", () => { var original = Point(1, judge: "NG"); var w = Workspace([original with { Judge = "OK" }]); w.BuildDirectCandidate([original.Key]); True(!w.ValidateCandidate(… |
| 236 | assignment | 값을 대상에 대입합니다: Judge = "OK" |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, judge: "NG") |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([original with { Judge = "OK" }]) |
| 236 | local-declaration | 지역 변수를 선언합니다: var original = Point(1, judge: "NG"); |
| 236 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([original with { Judge = "OK" }]); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: original = Point(1, judge: "NG") |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([original with { Judge = "OK" }]) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([original.Key]) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("apply_requires_prior_validation", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); Throws(() => w.CreateApplySnapshot(false)); }) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CreateApplySnapshot(false)) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 239 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 239 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_roundtrip_retains_provenance_and_revalidates_candidate", () => { var w = Workspace(); var copy = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenceCopy(copy, [Key(2)], "QA copy"); w.ValidateCandi… |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy, [Key(2)], "QA copy") |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 242 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 242 | local-declaration | 지역 변수를 선언합니다: var copy = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 242 | variable-initializer | 변수의 초기값을 지정합니다: copy = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSessionJson(w.ExportSessionJson(), Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ExportSessionJson() |
| 243 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.GetPoint(Key(2)).ProxySource?.ReferenceKey == Key(1)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.GetPoint(Key(2)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.GetPoint(Key(2)).OriginalMeasurement == w.GetPoint(Key(2)).OriginalMeasurement) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.GetPoint(Key(2)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Candidate?.State == EN_MANUAL_CANDIDATE_STATE.Draft && fresh.Candidate.Validation is null && !fresh.IsBusy) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.ValidateCandidate(true).Ok) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(true) |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_roundtrip_keeps_applied_raw_ledger", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); Apply(w, "REV1"); var expected = w.Context!; var points = w.Points; var actua… |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 250 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 250 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 251 | local-declaration | 지역 변수를 선언합니다: var expected = w.Context!; |
| 251 | local-declaration | 지역 변수를 선언합니다: var points = w.Points; |
| 251 | local-declaration | 지역 변수를 선언합니다: var actual = w.ActiveOffsets; |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: expected = w.Context! |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: points = w.Points |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: actual = w.ActiveOffsets |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSessionJson(w.ExportSessionJson(), expected, points, actual, InsideField) |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ExportSessionJson() |
| 252 | local-declaration | 지역 변수를 선언합니다: var fresh = new CManualInspectionWorkspace(); |
| 252 | variable-initializer | 변수의 초기값을 지정합니다: fresh = new CManualInspectionWorkspace() |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Context!.RevisionId == "REV1" && fresh.Revisions.Count == 2) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.BuildDirectCandidate([Key(1)]) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.ValidateCandidate(false).Ok) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(false) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_restore_requires_actual_revision_and_values", () => { var w = Workspace(); var session = w.CaptureSession(); var fresh = Workspace(); Throws(() => fresh.RestoreSession(session, Initial with { RevisionId = … |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 257 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 257 | local-declaration | 지역 변수를 선언합니다: var session = w.CaptureSession(); |
| 257 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: session = w.CaptureSession() |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 258 | assignment | 값을 대상에 대입합니다: RevisionId = "OTHER" |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(session, Initial with { RevisionId = "OTHER" }, fresh.Points, fresh.ActiveOffsets, InsideField)) |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session, Initial with { RevisionId = "OTHER" }, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 259 | assignment | 값을 대상에 대입합니다: wrong[Key(1)] = new(1, 1) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ActiveOffsets.ToDictionary(pair => pair.Key, pair => pair.Value) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 259 | local-declaration | 지역 변수를 선언합니다: var wrong = fresh.ActiveOffsets.ToDictionary(pair => pair.Key, pair => pair.Value); |
| 259 | variable-initializer | 변수의 초기값을 지정합니다: wrong = fresh.ActiveOffsets.ToDictionary(pair => pair.Key, pair => pair.Value) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(session, Initial, fresh.Points, wrong, InsideField)) |
| 260 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session, Initial, fresh.Points, wrong, InsideField) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_restore_rejects_geometry_or_mask_mismatch", () => { var w = Workspace(); var session = w.CaptureSession(); var fresh = Workspace(); var moved = fresh.Points.Select(p => p.Key == Key(1) ? p with { YMm = p.Y… |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 264 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 264 | local-declaration | 지역 변수를 선언합니다: var session = w.CaptureSession(); |
| 264 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 264 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 264 | variable-initializer | 변수의 초기값을 지정합니다: session = w.CaptureSession() |
| 264 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 265 | assignment | 값을 대상에 대입합니다: YMm = p.YMm + .001 |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.Points.Select(p => p.Key == Key(1) ? p with { YMm = p.YMm + .001 } : p).ToArray() |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.Points.Select(p => p.Key == Key(1) ? p with { YMm = p.YMm + .001 } : p) |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 265 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == Key(1) ? p with { YMm = p.YMm + .001 } : p |
| 265 | local-declaration | 지역 변수를 선언합니다: var moved = fresh.Points.Select(p => p.Key == Key(1) ? p with { YMm = p.YMm + .001 } : p).ToArray(); |
| 265 | variable-initializer | 변수의 초기값을 지정합니다: moved = fresh.Points.Select(p => p.Key == Key(1) ? p with { YMm = p.YMm + .001 } : p).ToArray() |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(session, Initial, moved, fresh.ActiveOffsets, InsideField)) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session, Initial, moved, fresh.ActiveOffsets, InsideField) |
| 267 | assignment | 값을 대상에 대입합니다: Masked = true |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.Points.Select(p => p.Key == Key(1) ? p with { Masked = true } : p).ToArray() |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.Points.Select(p => p.Key == Key(1) ? p with { Masked = true } : p) |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 267 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == Key(1) ? p with { Masked = true } : p |
| 267 | local-declaration | 지역 변수를 선언합니다: var masked = fresh.Points.Select(p => p.Key == Key(1) ? p with { Masked = true } : p).ToArray(); |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: masked = fresh.Points.Select(p => p.Key == Key(1) ? p with { Masked = true } : p).ToArray() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(session, Initial, masked, fresh.ActiveOffsets, InsideField)) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session, Initial, masked, fresh.ActiveOffsets, InsideField) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_restore_missing_proxy_reference_provenance_invalidates_lineage", () => { var w = Workspace(); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenceCopy(p, [Key(2)], "QA"); var s = w.CaptureS… |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 272 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 272 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 272 | local-declaration | 지역 변수를 선언합니다: var s = w.CaptureSession(); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CaptureSession() |
| 273 | assignment | 값을 대상에 대입합니다: s = s with { Points = s.Points.Select(p => p.Key == Key(2) ? p with { OriginalMeasurement = null,ProxySource=p.ProxySource! with{ReferenceMeasurementToken=""} } : p).ToArray() } |
| 273 | assignment | 값을 대상에 대입합니다: Points = s.Points.Select(p => p.Key == Key(2) ? p with { OriginalMeasurement = null,ProxySource=p.ProxySource! with{ReferenceMeasurementToken=""} } : p).ToArray() |
| 273 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 273 | assignment | 값을 대상에 대입합니다: ProxySource=p.ProxySource! with{ReferenceMeasurementToken=""} |
| 273 | assignment | 값을 대상에 대입합니다: ReferenceMeasurementToken="" |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p => p.Key == Key(2) ? p with { OriginalMeasurement = null,ProxySource=p.ProxySource! with{ReferenceMeasurementToken=""} } : p).ToArray() |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Points.Select(p => p.Key == Key(2) ? p with { OriginalMeasurement = null,ProxySource=p.ProxySource! with{ReferenceMeasurementToken=""} } : p) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 273 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.Key == Key(2) ? p with { OriginalMeasurement = null,ProxySource=p.ProxySource! with{ReferenceMeasurementToken=""} } : p |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 274 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 274 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.Context!.LineageValid) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.BuildDirectCandidate([Key(2)])) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.BuildDirectCandidate([Key(2)]) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_proxy_error_original_is_valid_not_invented", () => { var w = Workspace([Point(1), Point(2, judge: "ERROR")]); var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenceCopy(p, [Key(2)], "QA"); va… |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1), Point(2, judge: "ERROR")]) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2, judge: "ERROR") |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(p, [Key(2)], "QA") |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 279 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1), Point(2, judge: "ERROR")]); |
| 279 | local-declaration | 지역 변수를 선언합니다: var p = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 279 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1), Point(2, judge: "ERROR")]) |
| 279 | variable-initializer | 변수의 초기값을 지정합니다: p = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1), Point(2, judge: "ERROR")]) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2, judge: "ERROR") |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(), Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 280 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace([Point(1), Point(2, judge: "ERROR")]); |
| 280 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace([Point(1), Point(2, judge: "ERROR")]) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Context!.LineageValid && fresh.GetPoint(Key(2)).OriginalMeasurement?.Judge == "ERROR") |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.GetPoint(Key(2)) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_running_restores_stopped_without_automatic_motion", () => { var w = Workspace(); w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); var fresh = Workspace();… |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)]) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 285 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(), Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 286 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 286 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Operation?.State == EN_MANUAL_OPERATION_STATE.Stopped && fresh.HasIncompleteMeasurements && !fresh.IsBusy) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.CreateApplySnapshot(false)) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.CreateApplySnapshot(false) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_applying_resets_approval_and_pending_file_write", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); var write = w.CreateApplySnapshot(false); var session = w.Captur… |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 292 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 292 | local-declaration | 지역 변수를 선언합니다: var write = w.CreateApplySnapshot(false); |
| 292 | local-declaration | 지역 변수를 선언합니다: var session = w.CaptureSession(); |
| 292 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 292 | variable-initializer | 변수의 초기값을 지정합니다: write = w.CreateApplySnapshot(false) |
| 292 | variable-initializer | 변수의 초기값을 지정합니다: session = w.CaptureSession() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session, Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 293 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 293 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.IsBusy && fresh.Candidate?.State == EN_MANUAL_CANDIDATE_STATE.Draft && fresh.Candidate.Validation is null) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.CreateApplySnapshot(false)) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.CreateApplySnapshot(false) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(write) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_pending_completed_overlap_rejected", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)])); var s = w.CaptureSession(); s = s wi… |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)])) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)]) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 299 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 299 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)])); |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 299 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)])) |
| 300 | assignment | 값을 대상에 대입합니다: s = s with { Operation = op with { CompletedKeys = new[] { Key(1) }, RemainingKeys = new[] { Key(1), Key(2) } } } |
| 300 | assignment | 값을 대상에 대입합니다: Operation = op with { CompletedKeys = new[] { Key(1) }, RemainingKeys = new[] { Key(1), Key(2) } } |
| 300 | assignment | 값을 대상에 대입합니다: CompletedKeys = new[] { Key(1) } |
| 300 | assignment | 값을 대상에 대입합니다: RemainingKeys = new[] { Key(1), Key(2) } |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 300 | local-declaration | 지역 변수를 선언합니다: var s = w.CaptureSession(); |
| 300 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CaptureSession() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField)) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 301 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_operation_coordinate_context_mismatch_rejected", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); var s = w.CaptureSession(); s = … |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 305 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 305 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); |
| 305 | local-declaration | 지역 변수를 선언합니다: var s = w.CaptureSession(); |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CaptureSession() |
| 306 | assignment | 값을 대상에 대입합니다: s = s with { Operation = op with { CoordinateSignature = "OLD_COORDINATE_CONFIGURATION" } } |
| 306 | assignment | 값을 대상에 대입합니다: Operation = op with { CoordinateSignature = "OLD_COORDINATE_CONFIGURATION" } |
| 306 | assignment | 값을 대상에 대입합니다: CoordinateSignature = "OLD_COORDINATE_CONFIGURATION" |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField)) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 307 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 307 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_operation_base_revision_mismatch_rejected", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); var s = w.CaptureSession(); s = s wit… |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 311 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 311 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); |
| 311 | local-declaration | 지역 변수를 선언합니다: var s = w.CaptureSession(); |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 311 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CaptureSession() |
| 312 | assignment | 값을 대상에 대입합니다: s = s with { Operation = op with { BaseRevisionId = "STALE_REVISION" } } |
| 312 | assignment | 값을 대상에 대입합니다: Operation = op with { BaseRevisionId = "STALE_REVISION" } |
| 312 | assignment | 값을 대상에 대입합니다: BaseRevisionId = "STALE_REVISION" |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField)) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 313 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 313 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_revision_parent_must_exist", () => { var w = Workspace(); var s = w.CaptureSession(); s = s with { Revisions = s.Revisions.Select(r => r with { ParentId = "MISSING_PARENT" }).ToArray() }; var fresh = Works… |
| 317 | assignment | 값을 대상에 대입합니다: s = s with { Revisions = s.Revisions.Select(r => r with { ParentId = "MISSING_PARENT" }).ToArray() } |
| 317 | assignment | 값을 대상에 대입합니다: Revisions = s.Revisions.Select(r => r with { ParentId = "MISSING_PARENT" }).ToArray() |
| 317 | assignment | 값을 대상에 대입합니다: ParentId = "MISSING_PARENT" |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Revisions.Select(r => r with { ParentId = "MISSING_PARENT" }).ToArray() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Revisions.Select(r => r with { ParentId = "MISSING_PARENT" }) |
| 317 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 317 | local-declaration | 지역 변수를 선언합니다: var s = w.CaptureSession(); |
| 317 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 317 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CaptureSession() |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField)) |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 318 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 318 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("capture_error_remains_incomplete_until_new_valid_response", () => { foreach (var judge in new[] { "ERROR", "UNMEASURED" }) { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KI… |
| 322 | foreach | 컬렉션 요소를 순회합니다: foreach (var judge in new[] { "ERROR", "UNMEASURED" }) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)]) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 324 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 324 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])); |
| 324 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 324 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1)])) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(null, null, judge, "FAILED_RESPONSE"), op.Id) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(null, null, judge, "FAILED_RESPONSE") |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.MarkOperationPointCompleted(op.Id, Key(1))) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(1)) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Error, judge) |
| 327 | local-declaration | 지역 변수를 선언합니다: var end = w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Error, judge); |
| 327 | variable-initializer | 변수의 초기값을 지정합니다: end = w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Error, judge) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.HasIncompleteMeasurements && end.Operation.RemainingKeys.SequenceEqual([Key(1)])) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: end.Operation.RemainingKeys.SequenceEqual([Key(1)]) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("valid_ng_response_is_measured_complete_with_no_auto_correction", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])); w.RecordMeasuremen… |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)]) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 333 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 333 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])); |
| 333 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 333 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(8, 0, "NG", "VALID_NG"), op.Id) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(8, 0, "NG", "VALID_NG") |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(1)) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id) |
| 335 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.HasIncompleteMeasurements && !end.AutoCorrectionAllowed && end.Operation.State == EN_MANUAL_OPERATION_STATE.CorrectionBlocked) |
| 335 | local-declaration | 지역 변수를 선언합니다: var end = w.CompleteOperation(op.Id); |
| 335 | variable-initializer | 변수의 초기값을 지정합니다: end = w.CompleteOperation(op.Id) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("restored_measured_delta_cannot_override_raw_error", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); var s = w.CaptureSession(); s = s with { Candidate = s.Candidate! with { Rows = s.Candidate.Rows.S… |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 339 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 339 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 339 | local-declaration | 지역 변수를 선언합니다: var s = w.CaptureSession(); |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 339 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CaptureSession() |
| 340 | assignment | 값을 대상에 대입합니다: s = s with { Candidate = s.Candidate! with { Rows = s.Candidate.Rows.Select(r => r with { Delta = new(5, -1), Final = new(5, -1) }).ToArray() } } |
| 340 | assignment | 값을 대상에 대입합니다: Candidate = s.Candidate! with { Rows = s.Candidate.Rows.Select(r => r with { Delta = new(5, -1), Final = new(5, -1) }).ToArray() } |
| 340 | assignment | 값을 대상에 대입합니다: Rows = s.Candidate.Rows.Select(r => r with { Delta = new(5, -1), Final = new(5, -1) }).ToArray() |
| 340 | assignment | 값을 대상에 대입합니다: Delta = new(5, -1) |
| 340 | assignment | 값을 대상에 대입합니다: Final = new(5, -1) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Candidate.Rows.Select(r => r with { Delta = new(5, -1), Final = new(5, -1) }).ToArray() |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: s.Candidate.Rows.Select(r => r with { Delta = new(5, -1), Final = new(5, -1) }) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5, -1) |
| 340 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5, -1) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(s, Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.ValidateCandidate(false).Ok) |
| 341 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(false) |
| 341 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 341 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 343 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_semantic_raw_with_new_response_uid_time_does_not_reset_ledger", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); Apply(w, "REV1"); var m = w.GetPoint(Key(1)).Original… |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 345 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 345 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 346 | local-declaration | 지역 변수를 선언합니다: var m = w.GetPoint(Key(1)).OriginalMeasurement!; |
| 346 | variable-initializer | 변수의 초기값을 지정합니다: m = w.GetPoint(Key(1)).OriginalMeasurement! |
| 347 | assignment | 값을 대상에 대입합니다: RawData = "New response UID=99999; timestamp changed; same semantic target/hole" |
| 347 | assignment | 값을 대상에 대입합니다: MeasuredAt = m.MeasuredAt.AddMinutes(1) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), m with { RawData = "New response UID=99999; timestamp changed; same semantic target/hole", MeasuredAt = m.MeasuredAt.AddMinutes(1) }) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: m.MeasuredAt.AddMinutes(1) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 348 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_completed_operation_can_reference_applied_parent_revision", () => { var w = Workspace(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])); w.RecordMeasure… |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)]) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 352 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 352 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])); |
| 352 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 352 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1)])) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(1, 1, raw: "FRESH_QA"), op.Id) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, raw: "FRESH_QA") |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(op.Id, Key(1)) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.CompleteOperation(op.Id).AutoCorrectionAllowed) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV1") |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(), w.Context!, w.Points, w.ActiveOffsets, InsideField) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 355 | local-declaration | 지역 변수를 선언합니다: var fresh = new CManualInspectionWorkspace(); |
| 355 | variable-initializer | 변수의 초기값을 지정합니다: fresh = new CManualInspectionWorkspace() |
| 356 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Operation!.BaseRevisionId == Initial.RevisionId && fresh.Context!.RevisionId == "REV1" && !fresh.HasIncompleteMeasurements && !fresh.IsBusy) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("masked_unassigned_head_zero_is_marker_only_without_coordinate_evidence", () => { var masked = Point(1, head: 1) with { HeadNo = 0, Masked = true }; var w = Workspace([masked, Point(2)]); True(w.Points.Count == 2);… |
| 360 | assignment | 값을 대상에 대입합니다: HeadNo = 0 |
| 360 | assignment | 값을 대상에 대입합니다: Masked = true |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, head: 1) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([masked, Point(2)]) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 360 | local-declaration | 지역 변수를 선언합니다: var masked = Point(1, head: 1) with { HeadNo = 0, Masked = true }; |
| 360 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([masked, Point(2)]); |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: masked = Point(1, head: 1) with { HeadNo = 0, Masked = true } |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([masked, Point(2)]) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Points.Count == 2) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [masked.Key])) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [masked.Key]) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BuildDirectCandidate([masked.Key])) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([masked.Key]) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewReferenceCopy(masked.Key,[Key(2)])) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(masked.Key,[Key(2)]) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 363 | assignment | 값을 대상에 대입합니다: Masked = false |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => Workspace([masked with { Masked = false }])) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([masked with { Masked = false }]) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("imported_result_is_not_direct_reference_until_new_measurement", () => { var imported = Point(1) with { Source = "IMPORTED" }; var w = Workspace([imported, Point(2)]); Throws(() => w.BuildDirectCandidate([imported.… |
| 367 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([imported, Point(2)]) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 367 | local-declaration | 지역 변수를 선언합니다: var imported = Point(1) with { Source = "IMPORTED" }; |
| 367 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([imported, Point(2)]); |
| 367 | variable-initializer | 변수의 초기값을 지정합니다: imported = Point(1) with { Source = "IMPORTED" } |
| 367 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([imported, Point(2)]) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BuildDirectCandidate([imported.Key])) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([imported.Key]) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.PreviewReferenceCopy(imported.Key, [Key(2)])) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(imported.Key, [Key(2)]) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(imported.Key, Measurement(1, 1, raw: "NATIVE_NEW")) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1, 1, raw: "NATIVE_NEW") |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([imported.Key]) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 371 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("native_reference_copy_preserves_old_imported_original_frame", () => { var imported = Point(2) with { Source = "IMPORTED", OriginalMeasurement = Point(2).OriginalMeasurement! with { CoordinateSignature = "OLD_IMPOR… |
| 373 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 373 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = Point(2).OriginalMeasurement! with { CoordinateSignature = "OLD_IMPORTED_FRAME" } |
| 373 | assignment | 값을 대상에 대입합니다: CoordinateSignature = "OLD_IMPORTED_FRAME" |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 373 | local-declaration | 지역 변수를 선언합니다: var imported = Point(2) with { Source = "IMPORTED", OriginalMeasurement = Point(2).OriginalMeasurement! with { CoordinateSignature = "OLD_IMPORTED_FRAME" } }; |
| 373 | variable-initializer | 변수의 초기값을 지정합니다: imported = Point(2) with { Source = "IMPORTED", OriginalMeasurement = Point(2).OriginalMeasurement! with { CoordinateSignature = "OLD_IMPORTED_FRAME" } } |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1), imported]) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy, [Key(2)], "Current native reference for old result") |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 374 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1), imported]); |
| 374 | local-declaration | 지역 변수를 선언합니다: var copy = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1), imported]) |
| 374 | variable-initializer | 변수의 초기값을 지정합니다: copy = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).OriginalMeasurement!.CoordinateSignature == "OLD_IMPORTED_FRAME") |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1), imported]) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(), Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 376 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace([Point(1), imported]); |
| 376 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace([Point(1), imported]) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Context!.LineageValid && fresh.GetPoint(Key(2)).ProxySource?.OriginalSource == "IMPORTED") |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.GetPoint(Key(2)) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.ValidateCandidate(true).Ok) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(true) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("missing_proxy_original_is_excluded_as_unknown_in_original_scatter", () => { var p = Point(1) with { Source = "MANUAL", OriginalMeasurement = null, ProxySource = new(Key(2), "OK", 3, -2, new(3, -2), "unknown origin… |
| 381 | assignment | 값을 대상에 대입합니다: Source = "MANUAL" |
| 381 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 381 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 381 | local-declaration | 지역 변수를 선언합니다: var p = Point(1) with { Source = "MANUAL", OriginalMeasurement = null, ProxySource = new(Key(2), "OK", 3, -2, new(3, -2), "unknown original", Initial.RunId, DateTimeOffset.UtcNow) }; |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: p = Point(1) with { Source = "MANUAL", OriginalMeasurement = null, ProxySource = new(Key(2), "OK", 3, -2, new(3, -2), "unknown original", Initial.RunId, DateTimeOffset.UtcNow) } |
| 382 | assignment | 값을 대상에 대입합니다: ProxySource = new(Key(2), "OK", 3, -2, new(3, -2), "unknown original", Initial.RunId, DateTimeOffset.UtcNow) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Key(2), "OK", 3, -2, new(3, -2), "unknown original", Initial.RunId, DateTimeOffset.UtcNow) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 382 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3, -2) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionWorkspace.ComputeScatter([p], true) |
| 383 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(m.Count == 0 && m.ExcludedInvalid == 1 && m.ExcludedUnmeasured == 0) |
| 383 | local-declaration | 지역 변수를 선언합니다: var m = CManualInspectionWorkspace.ComputeScatter([p], true); |
| 383 | variable-initializer | 변수의 초기값을 지정합니다: m = CManualInspectionWorkspace.ComputeScatter([p], true) |
| 385 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("remeasurement_history_retains_previous_raw_and_proxy_state", () => { var w = Workspace(); var before = w.GetPoint(Key(2)).OriginalMeasurement; var copy = w.PreviewReferenceCopy(Key(1), [Key(2)]); w.ConfirmReferenc… |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy, [Key(2)], "QA copy") |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 387 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 387 | local-declaration | 지역 변수를 선언합니다: var before = w.GetPoint(Key(2)).OriginalMeasurement; |
| 387 | local-declaration | 지역 변수를 선언합니다: var copy = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 387 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 387 | variable-initializer | 변수의 초기값을 지정합니다: before = w.GetPoint(Key(2)).OriginalMeasurement |
| 387 | variable-initializer | 변수의 초기값을 지정합니다: copy = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2), Measurement(.5, .25, raw: "NEW_NATIVE_RAW")) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5, .25, raw: "NEW_NATIVE_RAW") |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 388 | local-declaration | 지역 변수를 선언합니다: var history = w.CaptureSession().History; |
| 388 | variable-initializer | 변수의 초기값을 지정합니다: history = w.CaptureSession().History |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(history.Any(h => h.Key == Key(2) && h.Before.ProxySource is not null && h.OriginalBefore == before && h.OriginalAfter?.RawToken == "NEW_NATIVE_RAW")) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: history.Any(h => h.Key == Key(2) && h.Before.ProxySource is not null && h.OriginalBefore == before && h.OriginalAfter?.RawToken == "NEW_NATIVE_RAW") |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(), Initial, fresh.Points, fresh.ActiveOffsets, InsideField) |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 390 | local-declaration | 지역 변수를 선언합니다: var fresh = Workspace(); |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: fresh = Workspace() |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.CaptureSession().History.Any(h => h.OriginalBefore?.RawData == before!.RawData)) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.CaptureSession().History.Any(h => h.OriginalBefore?.RawData == before!.RawData) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.CaptureSession() |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_quantization_is_reflected_in_active_base_and_candidate", () => { var w = Workspace([Point(1, 1.234567, -2.345678)]); w.BuildDirectCandidate([Key(1)]); True(w.ValidateCandidate(false).Ok); var snapshot = w.Cre… |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 1.234567, -2.345678)]) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 1.234567, -2.345678) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 395 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 1.234567, -2.345678)]); |
| 395 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 1.234567, -2.345678)]) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(snapshot.ValuesByPointKey[Key(1)], 1.235, -2.346) |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 396 | local-declaration | 지역 변수를 선언합니다: var snapshot = w.CreateApplySnapshot(false); |
| 396 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = w.CreateApplySnapshot(false) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot, "REV_FILE", "QA file precision") |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 1.235, -2.346) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.Candidate!.Rows.Single().Final, 1.235, -2.346) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Candidate!.Rows.Single() |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(), w.Context!, w.Points, w.ActiveOffsets, InsideField) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(fresh.ActiveOffsets[Key(1)], 1.235, -2.346) |
| 398 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 398 | local-declaration | 지역 변수를 선언합니다: var fresh = new CManualInspectionWorkspace(); |
| 398 | variable-initializer | 변수의 초기값을 지정합니다: fresh = new CManualInspectionWorkspace() |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_writer_values_beyond_quantization_tolerance_are_rejected", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); var snapshot = w.CreateApplySnapshot(false); var wrong =… |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 402 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 402 | local-declaration | 지역 변수를 선언합니다: var snapshot = w.CreateApplySnapshot(false); |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 402 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = w.CreateApplySnapshot(false) |
| 403 | assignment | 값을 대상에 대입합니다: wrong[Key(1)] = new(3.1, -2) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ValuesByPointKey.ToDictionary(pair => pair.Key, pair => pair.Value) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3.1, -2) |
| 403 | local-declaration | 지역 변수를 선언합니다: var wrong = snapshot.ValuesByPointKey.ToDictionary(pair => pair.Key, pair => pair.Value); |
| 403 | variable-initializer | 변수의 초기값을 지정합니다: wrong = snapshot.ValuesByPointKey.ToDictionary(pair => pair.Key, pair => pair.Value) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CommitApplied(snapshot, "REV_BAD_FILE", "QA wrong writer", wrong)) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot, "REV_BAD_FILE", "QA wrong writer", wrong) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 0, 0) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 404 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_writer_missing_point_is_rejected", () => { var w = Workspace(); w.BuildDirectCandidate([Key(1)]); w.ValidateCandidate(false); var snapshot = w.CreateApplySnapshot(false); var wrong = snapshot.ValuesByPointK… |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 408 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 408 | local-declaration | 지역 변수를 선언합니다: var snapshot = w.CreateApplySnapshot(false); |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 408 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = w.CreateApplySnapshot(false) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ValuesByPointKey.Where(pair => pair.Key != Key(2)).ToDictionary(pair => pair.Key, pair => pair.Value) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ValuesByPointKey.Where(pair => pair.Key != Key(2)) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 409 | local-declaration | 지역 변수를 선언합니다: var wrong = snapshot.ValuesByPointKey.Where(pair => pair.Key != Key(2)).ToDictionary(pair => pair.Key, pair => pair.Value); |
| 409 | variable-initializer | 변수의 초기값을 지정합니다: wrong = snapshot.ValuesByPointKey.Where(pair => pair.Key != Key(2)).ToDictionary(pair => pair.Key, pair => pair.Value) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CommitApplied(snapshot, "REV_MISSING", "QA missing key", wrong)) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot, "REV_MISSING", "QA missing key", wrong) |
| 410 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 412 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("actual_writer_sibling_beam_mismatch_is_rejected", () => { var a = Point(1); var b = Point(1, beam: 1); var w = Workspace([a, b]); w.BuildDirectCandidate([a.Key]); w.ValidateCandidate(false); var snapshot = w.Creat… |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, beam: 1) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a, b]) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 414 | local-declaration | 지역 변수를 선언합니다: var a = Point(1); |
| 414 | local-declaration | 지역 변수를 선언합니다: var b = Point(1, beam: 1); |
| 414 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([a, b]); |
| 414 | local-declaration | 지역 변수를 선언합니다: var snapshot = w.CreateApplySnapshot(false); |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: a = Point(1) |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: b = Point(1, beam: 1) |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([a, b]) |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = w.CreateApplySnapshot(false) |
| 415 | assignment | 값을 대상에 대입합니다: wrong[b.Key] = new(3.00025, -2) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ValuesByPointKey.ToDictionary(pair => pair.Key, pair => pair.Value) |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3.00025, -2) |
| 415 | local-declaration | 지역 변수를 선언합니다: var wrong = snapshot.ValuesByPointKey.ToDictionary(pair => pair.Key, pair => pair.Value); |
| 415 | variable-initializer | 변수의 초기값을 지정합니다: wrong = snapshot.ValuesByPointKey.ToDictionary(pair => pair.Key, pair => pair.Value) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CommitApplied(snapshot, "REV_BEAM_MISMATCH", "QA wrong sibling", wrong)) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot, "REV_BEAM_MISMATCH", "QA wrong sibling", wrong) |
| 416 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_quantization_rechecks_total_limit_before_reserving_write", () => { var w = Workspace([Point(1, 1.23459, 0)]); w.SetLimits(DefaultLimits with { MaxTotalUm = 1.2346 }); w.BuildDirectCandidate([Key(1)]); True(w.… |
| 420 | assignment | 값을 대상에 대입합니다: MaxTotalUm = 1.2346 |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 1.23459, 0)]) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 1.23459, 0) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { MaxTotalUm = 1.2346 }) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 420 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 1.23459, 0)]); |
| 420 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 1.23459, 0)]) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CreateApplySnapshot(false)) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 421 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy && w.Context!.RevisionId == Initial.RevisionId) |
| 423 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("file_quantization_rechecks_actual_field_before_reserving_write", () => { var w = Workspace([Point(1, 2500.00059, 0)], evaluator: (_, final, limit) => new(Math.Abs(final.XUm / 1000) <= limit.FieldWidthMm / 2, "synt… |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 2500.00059, 0)], evaluator: (_, final, limit) => new(Math.Abs(final.XUm / 1000) <= limit.FieldWidthMm / 2, "synthetic field edge")) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 2500.00059, 0) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Math.Abs(final.XUm / 1000) <= limit.FieldWidthMm / 2, "synthetic field edge") |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(final.XUm / 1000) |
| 425 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 2500.00059, 0)], evaluator: (_, final, limit) => new(Math.Abs(final.XUm / 1000) <= limit.FieldWidthMm / 2, "synthetic field edge")); |
| 425 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 2500.00059, 0)], evaluator: (_, final, limit) => new(Math.Abs(final.XUm / 1000) <= limit.FieldWidthMm / 2, "synthetic field edge")) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(new(5000, 5000, 5.0000012)) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(5000, 5000, 5.0000012) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 426 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.CreateApplySnapshot(false)) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy) |
| 429 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_run_old_session_cannot_clear_current_incomplete_measurements", () => { var w = Workspace(); var old = w.CaptureSession(); var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Ke… |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)])) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)]) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 431 | local-declaration | 지역 변수를 선언합니다: var w = Workspace(); |
| 431 | local-declaration | 지역 변수를 선언합니다: var old = w.CaptureSession(); |
| 431 | local-declaration | 지역 변수를 선언합니다: var op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)])); |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace() |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: old = w.CaptureSession() |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: op = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, [Key(1), Key(2)])) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(op.Id, EN_MANUAL_OPERATION_STATE.Stopped) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.HasIncompleteMeasurements) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.RestoreSession(old, Initial, w.Points, w.ActiveOffsets, InsideField)) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(old, Initial, w.Points, w.ActiveOffsets, InsideField) |
| 433 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.HasIncompleteMeasurements) |
| 436 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("applied_reference_copy_reuses_active_final_without_double_error", () => { var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); w.BuildDirectCandidate([Key(1)]); True(w.ValidateCandidate(… |
| 438 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(10, 0) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(10, 0) } |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 438 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); |
| 438 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV_REF") |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 13, 0) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(Key(1), [Key(2)]).Final, 13, 0) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 442 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("sibling_beam_apply_consumes_reference_old_raw_for_copy", () => { var reference = Point(1, 3, 0); var sibling = Point(1, 3, 0, beam: 1); var target = Point(2); var w = Workspace([reference, sibling, target], new() … |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0, beam: 1) |
| 444 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 444 | local-declaration | 지역 변수를 선언합니다: var reference = Point(1, 3, 0); |
| 444 | local-declaration | 지역 변수를 선언합니다: var sibling = Point(1, 3, 0, beam: 1); |
| 444 | local-declaration | 지역 변수를 선언합니다: var target = Point(2); |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: reference = Point(1, 3, 0) |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: sibling = Point(1, 3, 0, beam: 1) |
| 444 | variable-initializer | 변수의 초기값을 지정합니다: target = Point(2) |
| 445 | assignment | 값을 대상에 대입합니다: [reference.Key] = new(10, 0) |
| 445 | assignment | 값을 대상에 대입합니다: [sibling.Key] = new(10, 0) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([reference, sibling, target], new() { [reference.Key] = new(10, 0), [sibling.Key] = new(10, 0) }) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [reference.Key] = new(10, 0), [sibling.Key] = new(10, 0) } |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 445 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 445 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([reference, sibling, target], new() { [reference.Key] = new(10, 0), [sibling.Key] = new(10, 0) }); |
| 445 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([reference, sibling, target], new() { [reference.Key] = new(10, 0), [sibling.Key] = new(10, 0) }) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([sibling.Key]) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 446 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV_SIBLING") |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(reference.Key, [target.Key]).Final, 13, 0) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(reference.Key, [target.Key]) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([reference.Key]) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("other_shot_apply_does_not_consume_untouched_reference_raw", () => { var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); w.BuildDirectCandidate([Key(2)]); True(w.ValidateCandidate(false)… |
| 452 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(10, 0) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(10, 0) } |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 452 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 452 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); |
| 452 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 453 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV_OTHER") |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(Key(1), [Key(2)]).Final, 13, 0) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 454 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("copy_to_different_groups_keeps_same_unconsumed_reference_final", () => { var w = Workspace([Point(1, 3, 0), Point(2), Point(3)], new() { [Key(1)] = new(10, 0) }); var a = w.PreviewReferenceCopy(Key(1), [Key(2)]); … |
| 459 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(10, 0) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 3, 0), Point(2), Point(3)], new() { [Key(1)] = new(10, 0) }) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(10, 0) } |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 459 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 3, 0), Point(2), Point(3)], new() { [Key(1)] = new(10, 0) }); |
| 459 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 3, 0), Point(2), Point(3)], new() { [Key(1)] = new(10, 0) }) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(a.Final, 13, 0) |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(a, [Key(2)], "Group A") |
| 460 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 460 | local-declaration | 지역 변수를 선언합니다: var a = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 460 | variable-initializer | 변수의 초기값을 지정합니다: a = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 461 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(first, "REV_GROUP_A", "QA group A") |
| 461 | local-declaration | 지역 변수를 선언합니다: var first = w.CreateApplySnapshot(true); |
| 461 | variable-initializer | 변수의 초기값을 지정합니다: first = w.CreateApplySnapshot(true) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(3)]) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(b.Final, 13, 0) |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(b, [Key(3)], "Group B") |
| 462 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 462 | local-declaration | 지역 변수를 선언합니다: var b = w.PreviewReferenceCopy(Key(1), [Key(3)]); |
| 462 | variable-initializer | 변수의 초기값을 지정합니다: b = w.PreviewReferenceCopy(Key(1), [Key(3)]) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(second, "REV_GROUP_B", "QA group B") |
| 463 | local-declaration | 지역 변수를 선언합니다: var second = w.CreateApplySnapshot(true); |
| 463 | variable-initializer | 변수의 초기값을 지정합니다: second = w.CreateApplySnapshot(true) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)], 10, 0) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(2)], 13, 0) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(3)], 13, 0) |
| 464 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("rollback_reference_uses_saved_base_without_readding_consumed_raw", () => { var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); w.BuildDirectCandidate([Key(1)]); True(w.ValidateCandidate… |
| 468 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(10, 0) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(10, 0) } |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 468 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); |
| 468 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 469 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV_REF") |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(restore, "REV_RESTORE", "QA rollback") |
| 470 | local-declaration | 지역 변수를 선언합니다: var restore = w.CreateRestorePreviousSnapshot(); |
| 470 | variable-initializer | 변수의 초기값을 지정합니다: restore = w.CreateRestorePreviousSnapshot() |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(copy.Final,10,0) |
| 471 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(copy.ReferenceValueKind=="APPLIED_OFFSET"&&copy.ErrorXUm is null) |
| 471 | local-declaration | 지역 변수를 선언합니다: var copy=w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 471 | variable-initializer | 변수의 초기값을 지정합니다: copy=w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy,[Key(2)],"Saved base after rollback") |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],10,0) |
| 472 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1)).OriginalMeasurement is not null&&!w.GetPoint(Key(1)).HasFiniteError) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 473 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_restore_preserves_consumed_reference_final", () => { var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); w.BuildDirectCandidate([Key(1)]); True(w.ValidateCandidate(false).Ok); A… |
| 477 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(10, 0) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(10, 0) } |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 477 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); |
| 477 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV_REF") |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(), w.Context!, w.Points, w.ActiveOffsets, InsideField) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 479 | local-declaration | 지역 변수를 선언합니다: var fresh = new CManualInspectionWorkspace(); |
| 479 | variable-initializer | 변수의 초기값을 지정합니다: fresh = new CManualInspectionWorkspace() |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(fresh.PreviewReferenceCopy(Key(1), [Key(2)]).Final, 13, 0) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 480 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("fresh_reference_raw_after_apply_can_form_new_final", () => { var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); w.BuildDirectCandidate([Key(1)]); True(w.ValidateCandidate(false).Ok); A… |
| 484 | assignment | 값을 대상에 대입합니다: [Key(1)] = new(10, 0) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 3, 0) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() { [Key(1)] = new(10, 0) } |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 484 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(10, 0) |
| 484 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }); |
| 484 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 3, 0), Point(2)], new() { [Key(1)] = new(10, 0) }) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w, "REV_REF") |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(.5, -.25, raw: "FRESH_AFTER_APPLY")) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 486 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5, -.25, raw: "FRESH_AFTER_APPLY") |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(Key(1), [Key(2)]).Final, 13.5, -.25) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 487 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 488 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 491 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("apply_snapshot_consumed_tokens_include_native_siblings", () => { var a=Point(1);var sibling=Point(1,beam:1);var unrelated=Point(2);var w=Workspace([a,sibling,unrelated]); w.BuildDirectCandidate([a.Key]);True(w.Val… |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:1) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling,unrelated]) |
| 493 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 493 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,beam:1); |
| 493 | local-declaration | 지역 변수를 선언합니다: var unrelated=Point(2); |
| 493 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,sibling,unrelated]); |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,beam:1) |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: unrelated=Point(2) |
| 493 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,sibling,unrelated]) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 494 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(false); |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(false) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(snapshot.ConsumedMeasurements.Keys.ToHashSet().SetEquals([a.Key,sibling.Key])) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ConsumedMeasurements.Keys.ToHashSet().SetEquals([a.Key,sibling.Key]) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ConsumedMeasurements.Keys.ToHashSet() |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(snapshot.ConsumedMeasurements.Values.All(x=>!string.IsNullOrEmpty(x))) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ConsumedMeasurements.Values.All(x=>!string.IsNullOrEmpty(x)) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(x) |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_target_snapshot_does_not_consume_unrelated_reference_shot", () => { var w=Workspace();var preview=w.PreviewReferenceCopy(Key(1),[Key(2)]);w.ConfirmReferenceCopy(preview,[Key(2)],"QA"); True(w.ValidateCandid… |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(preview,[Key(2)],"QA") |
| 500 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 500 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 500 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewReferenceCopy(Key(1),[Key(2)]); |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 500 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 501 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 501 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(true); |
| 501 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(true) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!snapshot.ConsumedMeasurements.ContainsKey(Key(1))) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.ConsumedMeasurements.ContainsKey(Key(1)) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 502 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 504 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("tampered_consumed_token_dictionary_rejected_without_commit", () => { var w=Workspace();w.BuildDirectCandidate([Key(1)]);w.ValidateCandidate(false);var snapshot=w.CreateApplySnapshot(false); var tampered=snapshot w… |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 506 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 506 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 506 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(false); |
| 506 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 506 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(false) |
| 507 | assignment | 값을 대상에 대입합니다: ConsumedMeasurements=new Dictionary<string,string>{{Key(1),"FORGED"}} |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,string>{{Key(1),"FORGED"}} |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 507 | local-declaration | 지역 변수를 선언합니다: var tampered=snapshot with{ConsumedMeasurements=new Dictionary<string,string>{{Key(1),"FORGED"}}}; |
| 507 | variable-initializer | 변수의 초기값을 지정합니다: tampered=snapshot with{ConsumedMeasurements=new Dictionary<string,string>{{Key(1),"FORGED"}}} |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CommitApplied(tampered,"REV_FORGED","QA")) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(tampered,"REV_FORGED","QA") |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Context!.RevisionId==Initial.RevisionId) |
| 508 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("aborted_snapshot_does_not_consume_reference_or_sibling_raw", () => { var a=Point(1);var sibling=Point(1,beam:1);var w=Workspace([a,sibling,Point(2)]); w.BuildDirectCandidate([a.Key]);w.ValidateCandidate(false);var… |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:1) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling,Point(2)]) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 512 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 512 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,beam:1); |
| 512 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,sibling,Point(2)]); |
| 512 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 512 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,beam:1) |
| 512 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,sibling,Point(2)]) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 513 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(snapshot) |
| 513 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(false); |
| 513 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(false) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([sibling.Key]) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 514 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(a.Key,[Key(2)]).Final,3,-2) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(a.Key,[Key(2)]) |
| 515 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("older_raw_a_after_raw_b_is_still_consumed", () => { var w=Workspace();var a=w.GetPoint(Key(1)).OriginalMeasurement!; w.BuildDirectCandidate([Key(1)]);w.ValidateCandidate(false);var first=w.CreateApplySnapshot(fals… |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 520 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 520 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 520 | local-declaration | 지역 변수를 선언합니다: var a=w.GetPoint(Key(1)).OriginalMeasurement!; |
| 520 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 520 | variable-initializer | 변수의 초기값을 지정합니다: a=w.GetPoint(Key(1)).OriginalMeasurement! |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 521 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(first,"REV_A","QA") |
| 521 | local-declaration | 지역 변수를 선언합니다: var first=w.CreateApplySnapshot(false); |
| 521 | variable-initializer | 변수의 초기값을 지정합니다: first=w.CreateApplySnapshot(false) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(.5,-.5,raw:"RAW_B")) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5,-.5,raw:"RAW_B") |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 522 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"REV_B") |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),a) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 523 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.PreviewReferenceCopy(Key(1),[Key(2)]).Final,3.5,-2.5) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1),[Key(2)]) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.WasConsumed(Key(1),first.ConsumedMeasurements[Key(1)])) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(Key(1),first.ConsumedMeasurements[Key(1)]) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 524 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 526 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("session_keeps_all_consumed_raw_not_only_latest", () => { var w=Workspace();var a=w.GetPoint(Key(1)).OriginalMeasurement!; w.BuildDirectCandidate([Key(1)]);w.ValidateCandidate(false);Apply(w,"REV_A");w.RecordMeasur… |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 528 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 528 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 528 | local-declaration | 지역 변수를 선언합니다: var a=w.GetPoint(Key(1)).OriginalMeasurement!; |
| 528 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 528 | variable-initializer | 변수의 초기값을 지정합니다: a=w.GetPoint(Key(1)).OriginalMeasurement! |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"REV_A") |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(.5,0,raw:"RAW_B")) |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 529 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5,0,raw:"RAW_B") |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 530 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"REV_B") |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(w.CaptureSession(),w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 531 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 531 | local-declaration | 지역 변수를 선언합니다: var fresh=new CManualInspectionWorkspace(); |
| 531 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new CManualInspectionWorkspace() |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RecordMeasurement(Key(1),a) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.BuildDirectCandidate([Key(1)]) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!fresh.ValidateCandidate(false).Ok) |
| 532 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ValidateCandidate(false) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(fresh.ResolveReferenceFinal(Key(1)),3.5,-2) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.ResolveReferenceFinal(Key(1)) |
| 533 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 535 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("durable_seed_keeps_two_tokens_for_same_point", () => { var source=Workspace();source.BuildDirectCandidate([Key(1)]);source.ValidateCandidate(false);var a=source.CreateApplySnapshot(false);source.AbortApply(a); sou… |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.BuildDirectCandidate([Key(1)]) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.ValidateCandidate(false) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.CreateApplySnapshot(false) |
| 537 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.AbortApply(a) |
| 537 | local-declaration | 지역 변수를 선언합니다: var source=Workspace(); |
| 537 | local-declaration | 지역 변수를 선언합니다: var a=source.CreateApplySnapshot(false); |
| 537 | variable-initializer | 변수의 초기값을 지정합니다: source=Workspace() |
| 537 | variable-initializer | 변수의 초기값을 지정합니다: a=source.CreateApplySnapshot(false) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.RecordMeasurement(Key(1),Measurement(.5,0,raw:"RAW_B")) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5,0,raw:"RAW_B") |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.BuildDirectCandidate([Key(1)]) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.ValidateCandidate(false) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.CreateApplySnapshot(false) |
| 538 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.AbortApply(b) |
| 538 | local-declaration | 지역 변수를 선언합니다: var b=source.CreateApplySnapshot(false); |
| 538 | variable-initializer | 변수의 초기값을 지정합니다: b=source.CreateApplySnapshot(false) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SeedConsumedMeasurements(a.ConsumedMeasurements.Concat(b.ConsumedMeasurements)) |
| 539 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.ConsumedMeasurements.Concat(b.ConsumedMeasurements) |
| 539 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 539 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.WasConsumed(Key(1),a.ConsumedMeasurements[Key(1)])&&w.WasConsumed(Key(1),b.ConsumedMeasurements[Key(1)])) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(Key(1),a.ConsumedMeasurements[Key(1)]) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(Key(1),b.ConsumedMeasurements[Key(1)]) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 540 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ResolveReferenceFinal(Key(1)),0,0) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceFinal(Key(1)) |
| 541 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ResolveReferenceFinal(Key(2)),1,1) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ResolveReferenceFinal(Key(2)) |
| 542 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 544 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("consumed_companion_does_not_block_fresh_driving_beam", () => { var a=Point(1);var sibling=Point(1,beam:1);var w=Workspace([a,sibling,Point(2)]); w.BuildDirectCandidate([a.Key]);w.ValidateCandidate(false);Apply(w,"… |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1,beam:1) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([a,sibling,Point(2)]) |
| 546 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 546 | local-declaration | 지역 변수를 선언합니다: var a=Point(1); |
| 546 | local-declaration | 지역 변수를 선언합니다: var sibling=Point(1,beam:1); |
| 546 | local-declaration | 지역 변수를 선언합니다: var w=Workspace([a,sibling,Point(2)]); |
| 546 | variable-initializer | 변수의 초기값을 지정합니다: a=Point(1) |
| 546 | variable-initializer | 변수의 초기값을 지정합니다: sibling=Point(1,beam:1) |
| 546 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace([a,sibling,Point(2)]) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 547 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Apply(w,"REV_A") |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(a.Key,Measurement(.5,0,raw:"FRESH_DRIVING")) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(.5,0,raw:"FRESH_DRIVING") |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([a.Key]) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 548 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(next.ConsumedMeasurements.ContainsKey(sibling.Key)) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: next.ConsumedMeasurements.ContainsKey(sibling.Key) |
| 549 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(next,"REV_FRESH","QA") |
| 549 | local-declaration | 지역 변수를 선언합니다: var next=w.CreateApplySnapshot(false); |
| 549 | variable-initializer | 변수의 초기값을 지정합니다: next=w.CreateApplySnapshot(false) |
| 550 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[a.Key],3.5,-2) |
| 553 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_run_changed_beam_display_keeps_opaque_history_on_restore", () => { var w=Workspace();w.BuildDirectCandidate([Key(1)]);w.ValidateCandidate(false);var snapshot=w.CreateApplySnapshot(false);w.CommitApplied(snaps… |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 555 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot,"REV_A","QA") |
| 555 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 555 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(false); |
| 555 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 555 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(false) |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 556 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 556 | local-declaration | 지역 변수를 선언합니다: var token=snapshot.ConsumedMeasurements[Key(1)]; |
| 556 | local-declaration | 지역 변수를 선언합니다: var other=Point(2); |
| 556 | local-declaration | 지역 변수를 선언합니다: var value=w.ActiveOffsets[other.Key]; |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: token=snapshot.ConsumedMeasurements[Key(1)] |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: other=Point(2) |
| 556 | variable-initializer | 변수의 초기값을 지정합니다: value=w.ActiveOffsets[other.Key] |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(w.Context!,[other],new Dictionary<string,ST_MANUAL_OFFSET>{{other.Key,value}},DefaultLimits,InsideField) |
| 557 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,ST_MANUAL_OFFSET>{{other.Key,value}} |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!session.AppliedMeasurements.ContainsKey(Key(1))) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.AppliedMeasurements.ContainsKey(Key(1)) |
| 558 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 558 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 558 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 559 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSession(session,w.Context!,w.Points,w.ActiveOffsets,InsideField) |
| 559 | local-declaration | 지역 변수를 선언합니다: var fresh=new CManualInspectionWorkspace(); |
| 559 | variable-initializer | 변수의 초기값을 지정합니다: fresh=new CManualInspectionWorkspace() |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(fresh.Points.Count==1&&fresh.WasConsumed(Key(1),token)) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.WasConsumed(Key(1),token) |
| 560 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 563 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_run_old_session_cannot_erase_new_durable_consumed_history", () => { var w=Workspace();var old=w.CaptureSession(); w.SeedConsumedMeasurements([new KeyValuePair<string,string>(Key(1),"COMMITTED_EXTRA_TOKEN")]);… |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 565 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 565 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 565 | local-declaration | 지역 변수를 선언합니다: var old=w.CaptureSession(); |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 565 | variable-initializer | 변수의 초기값을 지정합니다: old=w.CaptureSession() |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SeedConsumedMeasurements([new KeyValuePair<string,string>(Key(1),"COMMITTED_EXTRA_TOKEN")]) |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new KeyValuePair<string,string>(Key(1),"COMMITTED_EXTRA_TOKEN") |
| 566 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 567 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(old,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.WasConsumed(Key(1),"COMMITTED_EXTRA_TOKEN")) |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(Key(1),"COMMITTED_EXTRA_TOKEN") |
| 568 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 571 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunStateSequenceChecks() |
| 572 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunOffsetInitChecks() |
| 573 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMeasurementWorkflowChecks() |
| 574 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBulkHistoryChecks() |
| 575 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunReferenceValueChecks() |
| 576 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRetryVisibilityChecks() |
| 577 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunFirstLoadStateChecks() |
| 578 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunInitRecoveryChecks() |
| 579 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunRepresentativeApplyChecks() |
| 580 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunCellCsvWorkflowChecks() |
| 581 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunReplacementWorkflowChecks() |
| 582 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunOffsetAccumulationChecks() |
| 583 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunPerformanceSafetyChecks() |
| 584 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunMultiCellBulkChecks() |
| 585 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(AppContext.BaseDirectory, "manual-inspection-results.json") |
| 585 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length == 2 && args[0] == "--report" ? args[1] : Path.Combine(AppContext.BaseDirectory, "manual-inspection-results.json") |
| 585 | local-declaration | 지역 변수를 선언합니다: var output = args.Length == 2 && args[0] == "--report" ? args[1] : Path.Combine(AppContext.BaseDirectory, "manual-inspection-results.json"); |
| 585 | variable-initializer | 변수의 초기값을 지정합니다: output = args.Length == 2 && args[0] == "--report" ? args[1] : Path.Combine(AppContext.BaseDirectory, "manual-inspection-results.json") |
| 586 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SourceInputs() |
| 586 | local-declaration | 지역 변수를 선언합니다: var report = new { schemaVersion = "a3-manual-inspection-core-tests/1", passed = Failed == 0, count = Results.Count, failed = Failed, tests = Results, sourceFiles = SourceInputs(), scope = "Linked production ManualInspection commo |
| 586 | variable-initializer | 변수의 초기값을 지정합니다: report = new { schemaVersion = "a3-manual-inspection-core-tests/1", passed = Failed == 0, count = Results.Count, failed = Failed, tests = Results, sourceFiles = SourceInputs(), scope = "Linked production ManualInspection common fi |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(output))!) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(output)) |
| 588 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(output) |
| 589 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(output, JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) + Environment.NewLine) |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }) |
| 589 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 590 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Core tests: {Results.Count - Failed}/{Results.Count} passed. Report: {output}") |
| 591 | conditional-expression | 조건에 따라 결과식을 선택합니다: Failed == 0 ? 0 : 1 |
| 591 | return | 호출자에게 값 또는 제어를 반환합니다: return Failed == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Main"]
 N0["L86 foreach"]
 M -->|포함| N0
 N1["L182 foreach"]
 M -->|포함| N1
 N2["L207 foreach"]
 M -->|포함| N2
 N3["L322 foreach"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Point` · L594–600

[tests/ManualInspection/Program.cs:594–600](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L594-L600)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Program.Point(int, double, double, string, int, int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | int | None | False /  |
| x | double | None | True / 3 |
| y | double | None | True / -2 |
| judge | string | None | True / "OK" |
| cell | int | None | True / 1 |
| head | int | None | True / 1 |
| beam | int | None | True / 11 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 596 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 597 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 597 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 596 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(valid ? x : null, valid ? y : null, judge, $"RAW-{cell}-{shot}-{beam}") |
| 596 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid ? x : null |
| 596 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid ? y : null |
| 596 | local-declaration | 지역 변수를 선언합니다: var valid = judge is "OK" or "NG"; |
| 596 | local-declaration | 지역 변수를 선언합니다: var m = Measurement(valid ? x : null, valid ? y : null, judge, $"RAW-{cell}-{shot}-{beam}"); |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: valid = judge is "OK" or "NG" |
| 596 | variable-initializer | 변수의 초기값을 지정합니다: m = Measurement(valid ? x : null, valid ? y : null, judge, $"RAW-{cell}-{shot}-{beam}") |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(shot, cell, head, beam) |
| 597 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Key(shot, cell, head, beam), cell, head, shot, beam, (shot % 5) * .1, (shot / 5) * .1) { Row = shot / 5, Column = shot % 5, Judge = judge, Source = valid ? "MEASURED" : "KEPT", ErrorXUm = valid ? x : null, ErrorYUm =… |
| 597 | return | 호출자에게 값 또는 제어를 반환합니다: return new(Key(shot, cell, head, beam), cell, head, shot, beam, (shot % 5) * .1, (shot / 5) * .1) { Row = shot / 5, Column = shot % 5, Judge = judge, Source = valid ? "MEASURED" : "KEPT", ErrorXUm = valid ? x : null, ErrorYUm = va |
| 598 | assignment | 값을 대상에 대입합니다: Row = shot / 5 |
| 598 | assignment | 값을 대상에 대입합니다: Column = shot % 5 |
| 598 | assignment | 값을 대상에 대입합니다: Judge = judge |
| 598 | assignment | 값을 대상에 대입합니다: Source = valid ? "MEASURED" : "KEPT" |
| 598 | assignment | 값을 대상에 대입합니다: ErrorXUm = valid ? x : null |
| 598 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid ? "MEASURED" : "KEPT" |
| 598 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid ? x : null |
| 599 | assignment | 값을 대상에 대입합니다: ErrorYUm = valid ? y : null |
| 599 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = m |
| 599 | conditional-expression | 조건에 따라 결과식을 선택합니다: valid ? y : null |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Key` · L601–601

[tests/ManualInspection/Program.cs:601–601](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L601-L601)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.Key(int, int, int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | int | None | False /  |
| cell | int | None | True / 1 |
| head | int | None | True / 1 |
| beam | int | None | True / 11 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Measurement` · L602–602

[tests/ManualInspection/Program.cs:602–602](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L602-L602)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Program.Measurement(double?, double?, string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double? | None | False /  |
| y | double? | None | False /  |
| judge | string | None | True / "OK" |
| raw | string | None | True / "RAW_DEFAULT" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 602 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 602 | assignment | 값을 대상에 대입합니다: RawData = "SyntheticRaw:" + raw |
| 602 | assignment | 값을 대상에 대입합니다: ScannerErrorXUm = x |
| 602 | assignment | 값을 대상에 대입합니다: ScannerErrorYUm = y |
| 602 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(judge, x, y, raw, Initial.RecipeId, Initial.RunId, Initial.CoordinateSignature) { RawData = "SyntheticRaw:" + raw, ScannerErrorXUm = x, ScannerErrorYUm = y } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Workspace` · L603–607

[tests/ManualInspection/Program.cs:603–607](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L603-L607)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Program.Workspace(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>?, System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| points | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>? | None | True / null |
| values | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>? | None | True / null |
| evaluator | Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator? | None | True / null |
| omitEvaluator | bool | None | True / false |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 606 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 606 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 606 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 606 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 606 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(Initial, points ?? [Point(1), Point(2, 1, 1), Point(3, -1, 2)], values ?? [], DefaultLimits, omitEvaluator ? null : evaluator ?? InsideField) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2, 1, 1) |
| 606 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3, -1, 2) |
| 606 | conditional-expression | 조건에 따라 결과식을 선택합니다: omitEvaluator ? null : evaluator ?? InsideField |
| 606 | local-declaration | 지역 변수를 선언합니다: var w = new CManualInspectionWorkspace(); |
| 606 | return | 호출자에게 값 또는 제어를 반환합니다: return w; |
| 606 | variable-initializer | 변수의 초기값을 지정합니다: w = new CManualInspectionWorkspace() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Apply` · L608–608

[tests/ManualInspection/Program.cs:608–608](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L608-L608)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Apply(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| revision | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 608 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 608 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 608 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(s, revision, "QA successful synthetic writer") |
| 608 | local-declaration | 지역 변수를 선언합니다: var s = w.CreateApplySnapshot(false); |
| 608 | variable-initializer | 변수의 초기값을 지정합니다: s = w.CreateApplySnapshot(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Offset` · L609–609

[tests/ManualInspection/Program.cs:609–609](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L609-L609)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Offset(Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| x | double | None | False /  |
| y | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 609 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 609 | Equal | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(value.XUm, x) |
| 609 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equal(value.YUm, y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Equal` · L610–610

[tests/ManualInspection/Program.cs:610–610](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L610-L610)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Equal(double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| actual | double | None | False /  |
| expected | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 610 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 610 | Math.Abs | resolved | double System.Math.Abs(double) |
| 610 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(actual) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(actual - expected) |
| 610 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Expected {expected:R}, actual {actual:R}") |
| 610 | if | 조건에 따라 분기합니다: if (!double.IsFinite(actual) &#124;&#124; Math.Abs(actual - expected) > 1e-8) |
| 610 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Expected {expected:R}, actual {actual:R}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Equal"]
 N0["L610 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `True` · L611–611

[tests/ManualInspection/Program.cs:611–611](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L611-L611)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.True(bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| condition | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 611 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 611 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Assertion failed") |
| 611 | if | 조건에 따라 분기합니다: if (!condition) |
| 611 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Assertion failed"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["True"]
 N0["L611 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Throws` · L612–612

[tests/ManualInspection/Program.cs:612–612](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L612-L612)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Throws(System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Action | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 612 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 612 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 612 | assignment | 값을 대상에 대입합니다: thrown = true |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 612 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Expected a rejection, but call succeeded") |
| 612 | catch | 지정 예외를 처리합니다: catch  |
| 612 | if | 조건에 따라 분기합니다: if (!thrown) |
| 612 | local-declaration | 지역 변수를 선언합니다: var thrown = false; |
| 612 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Expected a rejection, but call succeeded"); |
| 612 | try | 예외 처리 범위입니다: try |
| 612 | variable-initializer | 변수의 초기값을 지정합니다: thrown = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Throws"]
 N0["L612 catch"]
 M -->|포함| N0
 N1["L612 if"]
 M -->|포함| N1
 N2["L612 try"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Check` · L613–617

[tests/ManualInspection/Program.cs:613–617](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L613-L617)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Check(string, System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| test | System.Action | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 615 | test | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 615 | Results.Add | unresolved | None |
| 615 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 616 | Results.Add | unresolved | None |
| 616 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 616 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: test() |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new { name, passed = true }) |
| 615 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("PASS " + name) |
| 615 | try | 예외 처리 범위입니다: try |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new { name, passed = false, error = error.ToString() }) |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 616 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("FAIL " + name + ": " + error.Message) |
| 616 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Check"]
 N0["L615 try"]
 M -->|포함| N0
 N1["L616 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SourceInputs` · L618–624

[tests/ManualInspection/Program.cs:618–624](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/Program.cs#L618-L624)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object[] Program.SourceInputs(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | object[] |
| 소속 타입 | source:tests/ManualInspection/Program.cs:152:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| caller | string | None | True / "" |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 620 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 620 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 620 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 621 | Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") .OrderBy(p => p, StringComparer.Ordinal).Select(p => (object)new { path = Path.GetRelativePath(root, p).Replace('\\', '/'), sha256 = Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(p))).ToLowerInvariant() }).ToArray | unresolved | None |
| 621 | Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") .OrderBy(p => p, StringComparer.Ordinal).Select | candidate | OverloadResolutionFailure |
| 621 | Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") .OrderBy | resolved | System.Linq.IOrderedEnumerable<string> System.Collections.Generic.IEnumerable<string>.OrderBy<string, string>(System.Func<string, string>, System.Collections.Generic.IComparer<string>?) |
| 621 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string) |
| 621 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string, string) |
| 622 | Path.GetRelativePath(root, p).Replace | resolved | string string.Replace(char, char) |
| 622 | Path.GetRelativePath | resolved | string System.IO.Path.GetRelativePath(string, string) |
| 623 | Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(p))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 623 | Convert.ToHexString | candidate | OverloadResolutionFailure |
| 623 | SHA256.HashData | candidate | OverloadResolutionFailure |
| 623 | File.ReadAllBytes | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(Path.Combine(Path.GetDirectoryName(caller)!, "..", "..")) |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetDirectoryName(caller)!, "..", "..") |
| 620 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(caller) |
| 620 | local-declaration | 지역 변수를 선언합니다: var root = Path.GetFullPath(Path.Combine(Path.GetDirectoryName(caller)!, "..", "..")); |
| 620 | variable-initializer | 변수의 초기값을 지정합니다: root = Path.GetFullPath(Path.Combine(Path.GetDirectoryName(caller)!, "..", "..")) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root, "Drilling.Common", "Review", "ManualInspection") |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") .OrderBy(p => p, StringComparer.Ordinal) |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") .OrderBy(p => p, StringComparer.Ordinal).Select(p => (object)new { path = Path.GetRelativePath(root, p).Replace('\\', … |
| 621 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") .OrderBy(p => p, StringComparer.Ordinal).Select(p => (object)new { path = Path.GetRelativePath(root, p).Replace('\\', … |
| 621 | return | 호출자에게 값 또는 제어를 반환합니다: return Directory.EnumerateFiles(Path.Combine(root, "Drilling.Common", "Review", "ManualInspection"), "*.cs") .OrderBy(p => p, StringComparer.Ordinal).Select(p => (object)new { path = Path.GetRelativePath(root, p).Replace('\\', '/' |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetRelativePath(root, p).Replace('\\', '/') |
| 622 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetRelativePath(root, p) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(p))).ToLowerInvariant() |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(File.ReadAllBytes(p))) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(File.ReadAllBytes(p)) |
| 623 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllBytes(p) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
