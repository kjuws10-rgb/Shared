# tests/ManualInspection/BridgeWriterHarness/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | a90e6db6db9ca0b89841043af8aec7d74ba1108e69ece79060b5d43a6a5ef522 |
| 파일 분류 | code |
| 원본 크기/행 | 19,747 bytes / 217 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/7732334d1e1d1a8e4340.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 8–217 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Results | FieldDeclaration | L10–10 | System.Collections.Generic.List<object> Program.Results |
| Failed | FieldDeclaration | L11–11 | int Program.Failed |
| OptionalSourcePlan | FieldDeclaration | L12–12 | object? Program.OptionalSourcePlan |
| WorkRoot | FieldDeclaration | L13–13 | string Program.WorkRoot |
| FixedTime | FieldDeclaration | L14–14 | System.DateTimeOffset Program.FixedTime |
| Main | MethodDeclaration | L16–200 | System.Threading.Tasks.Task<int> Program.Main(string[]) |
| Parameters | MethodDeclaration | L202–203 | System.Collections.Generic.Dictionary<string, string> Program.Parameters(int, int) |
| Flip | MethodDeclaration | L204–204 | (double X, double Y) Program.Flip(double, double, int) |
| IsOn | MethodDeclaration | L205–205 | bool Program.IsOn(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| Shot | MethodDeclaration | L206–206 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Program.Shot(double, double, double, double, double, double) |
| Rows | MethodDeclaration | L207–207 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Program.Rows(double, double) |
| Fixture | MethodDeclaration | L208–208 | (string Root, Drilling.File.ReviewOffset.CReviewOffsetFile Store) Program.Fixture() |
| Source | MethodDeclaration | L209–209 | string Program.Source(string, string) |
| ActiveCount | MethodDeclaration | L210–210 | int Program.ActiveCount(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| Near | MethodDeclaration | L211–211 | void Program.Near(double, double, double) |
| True | MethodDeclaration | L212–212 | void Program.True(bool) |
| Throws | MethodDeclaration | L213–213 | void Program.Throws(System.Action) |
| ThrowsAsync | MethodDeclaration | L214–214 | System.Threading.Tasks.Task Program.ThrowsAsync(System.Func<System.Threading.Tasks.Task>) |
| Check | MethodDeclaration | L215–215 | System.Threading.Tasks.Task Program.Check(string, System.Action) |
| CheckAsync | MethodDeclaration | L216–216 | System.Threading.Tasks.Task Program.CheckAsync(string, System.Func<System.Threading.Tasks.Task>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Results` · L10–10

[tests/ManualInspection/BridgeWriterHarness/Program.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.Results |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: Results = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Failed` · L11–11

[tests/ManualInspection/BridgeWriterHarness/Program.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Failed |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `OptionalSourcePlan` · L12–12

[tests/ManualInspection/BridgeWriterHarness/Program.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object? Program.OptionalSourcePlan |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | object? |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `WorkRoot` · L13–13

[tests/ManualInspection/BridgeWriterHarness/Program.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.WorkRoot |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 13 | Path.GetTempPath | resolved | string System.IO.Path.GetTempPath() |
| 13 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 13 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(Path.GetTempPath(), "A3ManualInspectionWriterTests", Guid.NewGuid().ToString("N")) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetTempPath() |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: WorkRoot = Path.Combine(Path.GetTempPath(), "A3ManualInspectionWriterTests", Guid.NewGuid().ToString("N")) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `FixedTime` · L14–14

[tests/ManualInspection/BridgeWriterHarness/Program.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Program.FixedTime |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new | resolved | System.DateTimeOffset.DateTimeOffset(int, int, int, int, int, int, System.TimeSpan) |
| 14 | TimeSpan.FromHours | resolved | System.TimeSpan System.TimeSpan.FromHours(int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2026, 11, 20, 12, 0, 0, TimeSpan.FromHours(9)) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromHours(9) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: FixedTime = new(2026, 11, 20, 12, 0, 0, TimeSpan.FromHours(9)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Main` · L16–200

[tests/ManualInspection/BridgeWriterHarness/Program.cs:16–200](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L16-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<int> Program.Main(string[]) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task<int> |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | File.WriteAllText | unresolved | None |
| 21 | new CReviewOffsetFile(args[1]).LoadLatest | candidate | OverloadResolutionFailure |
| 21 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 22 | File.WriteAllText | unresolved | None |
| 25 | Check | candidate | OverloadResolutionFailure |
| 30 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 32 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | True | candidate | OverloadResolutionFailure |
| 36 | Check | candidate | OverloadResolutionFailure |
| 38 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 40 | CManualInspectionCoordinateBridge.FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |
| 41 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | Math.Abs | resolved | double System.Math.Abs(double) |
| 43 | Math.Abs | resolved | double System.Math.Abs(double) |
| 45 | Check | candidate | OverloadResolutionFailure |
| 49 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | new ST_REVIEW_OFFSET_ROW | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 52 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Check | candidate | OverloadResolutionFailure |
| 57 | CManualInspectionCoordinateBridge.FromFile | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromFile(Drilling.Common.Review.ST_REVIEW_OFFSET_ROW, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:37 |
| 57 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Check | candidate | OverloadResolutionFailure |
| 62 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 62 | CManualInspectionCoordinateBridge.ToFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45 |
| 62 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Check | candidate | OverloadResolutionFailure |
| 67 | Throws | candidate | OverloadResolutionFailure |
| 67 | CManualInspectionCoordinateBridge.FromStage | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromStage(double, double, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:27 |
| 67 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Throws | candidate | OverloadResolutionFailure |
| 68 | CManualInspectionCoordinateBridge.FromVision | candidate | OverloadResolutionFailure |
| 68 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Throws | candidate | OverloadResolutionFailure |
| 69 | CManualInspectionCoordinateBridge.ToFile | resolved | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW Drilling.Common.Review.CManualInspectionCoordinateBridge.ToFile(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, int, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:45 |
| 69 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 69 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 71 | Check | candidate | OverloadResolutionFailure |
| 76 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | (scale * 100).ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 77 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Shot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 80 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 80 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 80 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 81 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | True | candidate | OverloadResolutionFailure |
| 82 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 82 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | True | candidate | OverloadResolutionFailure |
| 86 | Check | candidate | OverloadResolutionFailure |
| 88 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Shot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 89 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 89 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 89 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Check | candidate | OverloadResolutionFailure |
| 94 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | p.Remove | resolved | bool System.Collections.Generic.Dictionary<string, string>.Remove(string) |
| 94 | True | candidate | OverloadResolutionFailure |
| 94 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 94 | Shot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 94 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 94 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 96 | Check | candidate | OverloadResolutionFailure |
| 98 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 98 | Shot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 98 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 98 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 99 | True | candidate | OverloadResolutionFailure |
| 99 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 99 | Shot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 99 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 99 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 101 | Check | candidate | OverloadResolutionFailure |
| 103 | Parameters | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | True | candidate | OverloadResolutionFailure |
| 103 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 103 | Shot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 103 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 103 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 103 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 105 | Environment.GetEnvironmentVariable | resolved | string? System.Environment.GetEnvironmentVariable(string) |
| 106 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 106 | Check | candidate | OverloadResolutionFailure |
| 108 | JsonSerializer.Deserialize<Dictionary<string, string>> | candidate | OverloadResolutionFailure |
| 108 | File.ReadAllText | unresolved | None |
| 109 | CShotCoordinatePlanBuilder.Build | resolved | Drilling.Common.Recipe.ST_SHOT_COORDINATE_PLAN Drilling.Common.Recipe.CShotCoordinatePlanBuilder.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:11 |
| 109 | new List<(ST_HEAD_SHOT_POINT Point, ST_MANUAL_FIELD_RESULT Field)> | resolved | System.Collections.Generic.List<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.List() |
| 110 | CRecipeShotMaskingPlan.Build | resolved | Drilling.Common.Recipe.CRecipeShotMaskingPlan Drilling.Common.Recipe.CRecipeShotMaskingPlan.Build(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:836 |
| 111 | plan.Shots.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>.Where<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT>(System.Func<Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, bool>) |
| 113 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |
| 114 | p.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, string>.TryGetValue(string, out string) |
| 114 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 115 | p.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, string>.TryGetValue(string, out string) |
| 115 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 116 | CReviewOffsetData.ToDesign | resolved | (double X, double Y) Drilling.Common.Recipe.CReviewOffsetData.ToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, int, double, double, bool) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1239 |
| 116 | CReviewOffsetData.IsDesignCoordinate | resolved | bool Drilling.Common.Recipe.CReviewOffsetData.IsDesignCoordinate(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1228 |
| 117 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 118 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 119 | CManualInspectionCoordinateBridge.EvaluateField | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Drilling.Common.Review.CManualInspectionCoordinateBridge.EvaluateField(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, System.Collections.Generic.IReadOnlyDictionary<string, string>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:58 |
| 119 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 120 | IsOn | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | IsOn | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | IsOn | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | p.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, string>.TryGetValue(string, out string) |
| 123 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 124 | Flip | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Math.Abs | resolved | double System.Math.Abs(double) |
| 126 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 126 | Near | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | True | candidate | OverloadResolutionFailure |
| 127 | Math.Abs | resolved | double System.Math.Abs(double) |
| 127 | Math.Abs | resolved | double System.Math.Abs(double) |
| 128 | outputs.Add | resolved | void System.Collections.Generic.List<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Add((Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)) |
| 130 | outputs.Where(o => !masking.EvaluateShot(o.Point).ShouldSkipLaser).ToArray | resolved | (Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)[] System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.ToArray<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>() |
| 130 | outputs.Where | resolved | System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)> System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Where<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>(System.Func<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), bool>) |
| 130 | masking.EvaluateShot | resolved | Drilling.Common.Recipe.ST_RECIPE_SHOT_MASKING_RESULT Drilling.Common.Recipe.CRecipeShotMaskingPlan.EvaluateShot(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:876 |
| 132 | outputs.Count | resolved | int System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Count<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>(System.Func<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), bool>) |
| 132 | outputs.Max | resolved | double System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Max<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>(System.Func<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), double>) |
| 132 | Math.Abs | resolved | double System.Math.Abs(double) |
| 133 | outputs.Max | resolved | double System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Max<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>(System.Func<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), double>) |
| 133 | Math.Abs | resolved | double System.Math.Abs(double) |
| 135 | executable.Count | resolved | int System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Count<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>(System.Func<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), bool>) |
| 137 | outputs.Where(o => !o.Field.Ok).Take(12).Select(o => o.Point.ShotKey).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 137 | outputs.Where(o => !o.Field.Ok).Take(12).Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Select<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), string>(System.Func<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), string>) |
| 137 | outputs.Where(o => !o.Field.Ok).Take | resolved | System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)> System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Take<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>(int) |
| 137 | outputs.Where | resolved | System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)> System.Collections.Generic.IEnumerable<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>.Where<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field)>(System.Func<(Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Point, Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field), bool>) |
| 138 | True | candidate | OverloadResolutionFailure |
| 141 | CheckAsync | candidate | OverloadResolutionFailure |
| 143 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 143 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 144 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 144 | True | candidate | OverloadResolutionFailure |
| 144 | actual.Rows.Single | unresolved | None |
| 144 | Near | candidate | OverloadResolutionFailure |
| 145 | True | candidate | OverloadResolutionFailure |
| 145 | f.Store.FindSourceApplication | candidate | OverloadResolutionFailure |
| 147 | CheckAsync | candidate | OverloadResolutionFailure |
| 149 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 149 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 149 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | ThrowsAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 150 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 151 | True | candidate | OverloadResolutionFailure |
| 151 | ActiveCount | candidate | OverloadResolutionFailure |
| 151 | Near | candidate | OverloadResolutionFailure |
| 153 | CheckAsync | candidate | OverloadResolutionFailure |
| 153 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 153 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | ThrowsAsync | candidate | OverloadResolutionFailure |
| 153 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 153 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | True | candidate | OverloadResolutionFailure |
| 153 | ActiveCount | candidate | OverloadResolutionFailure |
| 154 | CheckAsync | candidate | OverloadResolutionFailure |
| 156 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 156 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | new CReviewOffsetFile | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 157 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 157 | FixedTime.AddDays | resolved | System.DateTimeOffset System.DateTimeOffset.AddDays(double) |
| 158 | ThrowsAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | nextDay.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 158 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 158 | True | candidate | OverloadResolutionFailure |
| 158 | ActiveCount | candidate | OverloadResolutionFailure |
| 160 | CheckAsync | candidate | OverloadResolutionFailure |
| 160 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | ThrowsAsync | candidate | OverloadResolutionFailure |
| 160 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 160 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 160 | True | candidate | OverloadResolutionFailure |
| 160 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 161 | CheckAsync | candidate | OverloadResolutionFailure |
| 161 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 161 | c.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 161 | ThrowsAsync | candidate | OverloadResolutionFailure |
| 161 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 161 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 161 | True | candidate | OverloadResolutionFailure |
| 161 | Directory.Exists | resolved | bool System.IO.Directory.Exists(string?) |
| 162 | CheckAsync | candidate | OverloadResolutionFailure |
| 164 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 164 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 164 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | ThrowsAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 165 | new ST_REVIEW_OFFSET_ROW | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 165 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 166 | True | candidate | OverloadResolutionFailure |
| 166 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 166 | ActiveCount | candidate | OverloadResolutionFailure |
| 168 | CheckAsync | candidate | OverloadResolutionFailure |
| 170 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 170 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 170 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 170 | Path.GetDirectoryName | candidate | OverloadResolutionFailure |
| 171 | File.WriteAllText | unresolved | None |
| 171 | Path.Combine | candidate | OverloadResolutionFailure |
| 172 | ThrowsAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 172 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 173 | True | candidate | OverloadResolutionFailure |
| 173 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 173 | ActiveCount | candidate | OverloadResolutionFailure |
| 174 | True | candidate | OverloadResolutionFailure |
| 174 | Directory.EnumerateFiles(directory, "*.tmp", SearchOption.AllDirectories).Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>() |
| 174 | Directory.EnumerateFiles | candidate | OverloadResolutionFailure |
| 176 | CheckAsync | candidate | OverloadResolutionFailure |
| 178 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 178 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | Task.WhenAll | resolved | System.Threading.Tasks.Task<bool[]> System.Threading.Tasks.Task.WhenAll<bool>(System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task<bool>>) |
| 179 | new[] { s1, s2 }.Select | resolved | System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task<bool>> System.Collections.Generic.IEnumerable<string>.Select<string, System.Threading.Tasks.Task<bool>>(System.Func<string, int, System.Threading.Tasks.Task<bool>>) |
| 179 | Task.Run | resolved | System.Threading.Tasks.Task<bool> System.Threading.Tasks.Task.Run<bool>(System.Func<System.Threading.Tasks.Task<bool>?>) |
| 179 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 179 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 180 | True | candidate | OverloadResolutionFailure |
| 180 | outcomes.Count | unresolved | None |
| 180 | ActiveCount | candidate | OverloadResolutionFailure |
| 182 | CheckAsync | candidate | OverloadResolutionFailure |
| 184 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | f.Store.SaveNewIfUnchanged | candidate | OverloadResolutionFailure |
| 184 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | Source | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | f.Store.LoadLatest | candidate | OverloadResolutionFailure |
| 185 | Near | candidate | OverloadResolutionFailure |
| 185 | Near | candidate | OverloadResolutionFailure |
| 186 | Near | candidate | OverloadResolutionFailure |
| 186 | Near | candidate | OverloadResolutionFailure |
| 188 | CheckAsync | candidate | OverloadResolutionFailure |
| 190 | Fixture | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 190 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | f.Store.SaveNew | candidate | OverloadResolutionFailure |
| 190 | Rows | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | True | candidate | OverloadResolutionFailure |
| 190 | ActiveCount | candidate | OverloadResolutionFailure |
| 191 | f.Store.RollbackLatest | candidate | OverloadResolutionFailure |
| 191 | True | candidate | OverloadResolutionFailure |
| 191 | File.Exists | unresolved | None |
| 194 | RunHardeningCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 198 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 198 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 198 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 198 | File.WriteAllText | unresolved | None |
| 198 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, object? optionalSourcePlan, string scope>>(<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, object? optionalSourcePlan, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 198 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 199 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | if | 조건에 따라 분기합니다: if (args.Length == 3 && args[0] == "--probe-store-load") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(args[2] + ".started", "ready") |
| 21 | await | 비동기 완료를 기다립니다: await new CReviewOffsetFile(args[1]).LoadLatest("QA") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(args[1]).LoadLatest("QA") |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(args[1]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(args[2], "loaded") |
| 23 | return | 호출자에게 값 또는 제어를 반환합니다: return 0; |
| 25 | await | 비동기 완료를 기다립니다: await Check("vision_headflip_direction_matrix_128", () => { var cases = 0; for (var v = 0; v < 8; v++) for (var h = 0; h < 8; h++) foreach (var direction in new[] { -1, 1 }) { var p = Parameters(h, direction); var expected = Flip( |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("vision_headflip_direction_matrix_128", () => { var cases = 0; for (var v = 0; v < 8; v++) for (var h = 0; h < 8; h++) foreach (var direction in new[] { -1, 1 }) { var p = Parameters(h, direction); var expected = F… |
| 27 | local-declaration | 지역 변수를 선언합니다: var cases = 0; |
| 27 | variable-initializer | 변수의 초기값을 지정합니다: cases = 0 |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: v = 0 |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: h = 0 |
| 28 | for | 초기화·조건·증감이 있는 반복입니다: for (var v = 0; v < 8; v++) |
| 28 | for | 초기화·조건·증감이 있는 반복입니다: for (var h = 0; h < 8; h++) |
| 28 | foreach | 컬렉션 요소를 순회합니다: foreach (var direction in new[] { -1, 1 }) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(h, direction) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(.0013, -.0027, v) |
| 30 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(h, direction); |
| 30 | local-declaration | 지역 변수를 선언합니다: var expected = Flip(.0013, -.0027, v); |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters(h, direction) |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: expected = Flip(.0013, -.0027, v) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)v, p, 1) |
| 31 | local-declaration | 지역 변수를 선언합니다: var actual = CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)v, p, 1); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: actual = CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)v, p, 1) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.XUm, expected.X * 1000) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.YUm, expected.Y / direction * 1000) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cases == 128) |
| 36 | await | 비동기 완료를 기다립니다: await Check("stage_result_does_not_apply_vision_flip_twice", () => { var p = Parameters(7, -1); var stage = Flip(.0013, -.0027, 5); var raw = CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)5, p, 1 |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("stage_result_does_not_apply_vision_flip_twice", () => { var p = Parameters(7, -1); var stage = Flip(.0013, -.0027, 5); var raw = CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)5, … |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(7, -1) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(.0013, -.0027, 5) |
| 38 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(7, -1); |
| 38 | local-declaration | 지역 변수를 선언합니다: var stage = Flip(.0013, -.0027, 5); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters(7, -1) |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: stage = Flip(.0013, -.0027, 5) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)5, p, 1) |
| 39 | local-declaration | 지역 변수를 선언합니다: var raw = CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)5, p, 1); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: raw = CManualInspectionCoordinateBridge.FromVision(.0013, -.0027, (EN_VISION_FLIP_TYPE)5, p, 1) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromStage(stage.X, stage.Y, p, 1) |
| 40 | local-declaration | 지역 변수를 선언합니다: var csv = CManualInspectionCoordinateBridge.FromStage(stage.X, stage.Y, p, 1); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: csv = CManualInspectionCoordinateBridge.FromStage(stage.X, stage.Y, p, 1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(raw.XUm, csv.XUm) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(raw.YUm, csv.YUm) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(stage.X, stage.Y, (EN_VISION_FLIP_TYPE)5, p, 1) |
| 42 | local-declaration | 지역 변수를 선언합니다: var doubleFlip = CManualInspectionCoordinateBridge.FromVision(stage.X, stage.Y, (EN_VISION_FLIP_TYPE)5, p, 1); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: doubleFlip = CManualInspectionCoordinateBridge.FromVision(stage.X, stage.Y, (EN_VISION_FLIP_TYPE)5, p, 1) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Math.Abs(doubleFlip.XUm - raw.XUm) > .1 &#124;&#124; Math.Abs(doubleFlip.YUm - raw.YUm) > .1) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(doubleFlip.XUm - raw.XUm) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(doubleFlip.YUm - raw.YUm) |
| 45 | await | 비동기 완료를 기다립니다: await Check("legacy_scanner_offsets_decode_with_inverse_head_transform", () => { for (var h = 0; h < 8; h++) foreach (var direction in new[] { -1, 1 }) { var p = Parameters(h, direction); var row = new ST_REVIEW_OFFSET_ROW(1, "A1" |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_scanner_offsets_decode_with_inverse_head_transform", () => { for (var h = 0; h < 8; h++) foreach (var direction in new[] { -1, 1 }) { var p = Parameters(h, direction); var row = new ST_REVIEW_OFFSET_ROW(1, … |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: h = 0 |
| 47 | for | 초기화·조건·증감이 있는 반복입니다: for (var h = 0; h < 8; h++) |
| 47 | foreach | 컬렉션 요소를 순회합니다: foreach (var direction in new[] { -1, 1 }) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(h, direction) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(1, "A1", .0013, -.0027) |
| 49 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(h, direction); |
| 49 | local-declaration | 지역 변수를 선언합니다: var row = new ST_REVIEW_OFFSET_ROW(1, "A1", .0013, -.0027); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters(h, direction) |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: row = new ST_REVIEW_OFFSET_ROW(1, "A1", .0013, -.0027) |
| 50 | local-declaration | 지역 변수를 선언합니다: var x = row.ReviewOffsetX; |
| 50 | local-declaration | 지역 변수를 선언합니다: var y = row.ReviewOffsetY; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: x = row.ReviewOffsetX |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: y = row.ReviewOffsetY |
| 51 | assignment | 값을 대상에 대입합니다: x = -x |
| 51 | assignment | 값을 대상에 대입합니다: y = -y |
| 51 | assignment | 값을 대상에 대입합니다: (x, y) = (y, x) |
| 51 | if | 조건에 따라 분기합니다: if ((h & 1) != 0) |
| 51 | if | 조건에 따라 분기합니다: if ((h & 2) != 0) |
| 51 | if | 조건에 따라 분기합니다: if ((h & 4) != 0) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(row, p, 1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.XUm, x * 1000) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.YUm, y / direction * 1000) |
| 52 | local-declaration | 지역 변수를 선언합니다: var actual = CManualInspectionCoordinateBridge.FromFile(row, p, 1); |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: actual = CManualInspectionCoordinateBridge.FromFile(row, p, 1) |
| 55 | await | 비동기 완료를 기다립니다: await Check("design_file_offsets_have_no_double_axis_conversion", () => { var actual = CManualInspectionCoordinateBridge.FromFile(new(1, "A1", .0013, -.0027) { IsDesignCoordinate = true }, Parameters(7, -1), 1); Near(actual.XUm, 1 |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("design_file_offsets_have_no_double_axis_conversion", () => { var actual = CManualInspectionCoordinateBridge.FromFile(new(1, "A1", .0013, -.0027) { IsDesignCoordinate = true }, Parameters(7, -1), 1); Near(actual.XU… |
| 57 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromFile(new(1, "A1", .0013, -.0027) { IsDesignCoordinate = true }, Parameters(7, -1), 1) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, "A1", .0013, -.0027) { IsDesignCoordinate = true } |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(7, -1) |
| 57 | local-declaration | 지역 변수를 선언합니다: var actual = CManualInspectionCoordinateBridge.FromFile(new(1, "A1", .0013, -.0027) { IsDesignCoordinate = true }, Parameters(7, -1), 1); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: actual = CManualInspectionCoordinateBridge.FromFile(new(1, "A1", .0013, -.0027) { IsDesignCoordinate = true }, Parameters(7, -1), 1) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.XUm, 1.3) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.YUm, -2.7) |
| 60 | await | 비동기 완료를 기다립니다: await Check("to_file_converts_um_to_design_mm_and_matrix_identity", () => { var p = new ST_MANUAL_POINT("QA", 2, 1, 28, 11, 0, 0); var row = CManualInspectionCoordinateBridge.ToFile(p, 27, new(1.234567, -2.345678)); True(row.CellI |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("to_file_converts_um_to_design_mm_and_matrix_identity", () => { var p = new ST_MANUAL_POINT("QA", 2, 1, 28, 11, 0, 0); var row = CManualInspectionCoordinateBridge.ToFile(p, 27, new(1.234567, -2.345678)); True(row.C… |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT("QA", 2, 1, 28, 11, 0, 0) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.ToFile(p, 27, new(1.234567, -2.345678)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1.234567, -2.345678) |
| 62 | local-declaration | 지역 변수를 선언합니다: var p = new ST_MANUAL_POINT("QA", 2, 1, 28, 11, 0, 0); |
| 62 | local-declaration | 지역 변수를 선언합니다: var row = CManualInspectionCoordinateBridge.ToFile(p, 27, new(1.234567, -2.345678)); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: p = new ST_MANUAL_POINT("QA", 2, 1, 28, 11, 0, 0) |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: row = CManualInspectionCoordinateBridge.ToFile(p, 27, new(1.234567, -2.345678)) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(row.CellId == 2 && row.ShotId == "A2" && row.IsDesignCoordinate) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(row.ReviewOffsetX, .001234567) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(row.ReviewOffsetY, -.002345678) |
| 65 | await | 비동기 완료를 기다립니다: await Check("nonfinite_raw_and_file_output_rejected", () => { Throws(() => CManualInspectionCoordinateBridge.FromStage(double.NaN, 0, Parameters(), 1)); Throws(() => CManualInspectionCoordinateBridge.FromVision(0, double.PositiveI |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("nonfinite_raw_and_file_output_rejected", () => { Throws(() => CManualInspectionCoordinateBridge.FromStage(double.NaN, 0, Parameters(), 1)); Throws(() => CManualInspectionCoordinateBridge.FromVision(0, double.Posit… |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => CManualInspectionCoordinateBridge.FromStage(double.NaN, 0, Parameters(), 1)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromStage(double.NaN, 0, Parameters(), 1) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => CManualInspectionCoordinateBridge.FromVision(0, double.PositiveInfinity, 0, Parameters(), 1)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision(0, double.PositiveInfinity, 0, Parameters(), 1) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters() |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => CManualInspectionCoordinateBridge.ToFile(new("QA", 1, 1, 1, 11, 0, 0), 1, new(double.NaN, 0))) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.ToFile(new("QA", 1, 1, 1, 11, 0, 0), 1, new(double.NaN, 0)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("QA", 1, 1, 1, 11, 0, 0) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(double.NaN, 0) |
| 71 | await | 비동기 완료를 기다립니다: await Check("mof_following_y_removed_and_review_scale_applied_once_48", () => { var cases = 0; for (var h = 0; h < 8; h++) foreach (var direction in new[] { -1, 1 }) foreach (var scale in new[] { 0d, .5, 1.5 }) { var p = Parameter |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("mof_following_y_removed_and_review_scale_applied_once_48", () => { var cases = 0; for (var h = 0; h < 8; h++) foreach (var direction in new[] { -1, 1 }) foreach (var scale in new[] { 0d, .5, 1.5 }) { var p = Param… |
| 73 | local-declaration | 지역 변수를 선언합니다: var cases = 0; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: cases = 0 |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: h = 0 |
| 74 | for | 초기화·조건·증감이 있는 반복입니다: for (var h = 0; h < 8; h++) |
| 74 | foreach | 컬렉션 요소를 순회합니다: foreach (var direction in new[] { -1, 1 }) |
| 74 | foreach | 컬렉션 요소를 순회합니다: foreach (var scale in new[] { 0d, .5, 1.5 }) |
| 76 | assignment | 값을 대상에 대입합니다: p["REVIEW_OFFSET_SCALE"] = (scale * 100).ToString("R", CultureInfo.InvariantCulture) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters(h, direction) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (scale * 100).ToString("R", CultureInfo.InvariantCulture) |
| 76 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(h, direction); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters(h, direction) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(1.25, -1200, h) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(.4, 0, h) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(.003 * scale, -.002 * direction * scale, h) |
| 77 | local-declaration | 지역 변수를 선언합니다: var follow = Flip(1.25, -1200, h); |
| 77 | local-declaration | 지역 변수를 선언합니다: var shift = Flip(.4, 0, h); |
| 77 | local-declaration | 지역 변수를 선언합니다: var oldReview = Flip(.003 * scale, -.002 * direction * scale, h); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: follow = Flip(1.25, -1200, h) |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: shift = Flip(.4, 0, h) |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: oldReview = Flip(.003 * scale, -.002 * direction * scale, h) |
| 78 | local-declaration | 지역 변수를 선언합니다: var oldFinalX = .11 + oldReview.X; |
| 78 | local-declaration | 지역 변수를 선언합니다: var oldFinalY = -.12 + oldReview.Y; |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: oldFinalX = .11 + oldReview.X |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: oldFinalY = -.12 + oldReview.Y |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shot(follow.X + shift.X + oldFinalX, follow.Y + shift.Y + oldFinalY, oldFinalX, oldFinalY, oldReview.X, oldReview.Y) |
| 79 | local-declaration | 지역 변수를 선언합니다: var shot = Shot(follow.X + shift.X + oldFinalX, follow.Y + shift.Y + oldFinalY, oldFinalX, oldFinalY, oldReview.X, oldReview.Y); |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: shot = Shot(follow.X + shift.X + oldFinalX, follow.Y + shift.Y + oldFinalY, oldFinalX, oldFinalY, oldReview.X, oldReview.Y) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(shot, new(3, -2), new(13, -22), p, new(100, 1000, 5)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(3, -2) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(13, -22) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100, 1000, 5) |
| 80 | local-declaration | 지역 변수를 선언합니다: var actual = CManualInspectionCoordinateBridge.EvaluateField(shot, new(3, -2), new(13, -22), p, new(100, 1000, 5)); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: actual = CManualInspectionCoordinateBridge.EvaluateField(shot, new(3, -2), new(13, -22), p, new(100, 1000, 5)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(1.65, 0, h) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(.010 * scale, -.020 * direction * scale, h) |
| 81 | local-declaration | 지역 변수를 선언합니다: var stationary = Flip(1.65, 0, h); |
| 81 | local-declaration | 지역 변수를 선언합니다: var delta = Flip(.010 * scale, -.020 * direction * scale, h); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: stationary = Flip(1.65, 0, h) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: delta = Flip(.010 * scale, -.020 * direction * scale, h) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.Ok) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.ScannerXMm!.Value, stationary.X + oldFinalX + delta.X) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.ScannerYMm!.Value, stationary.Y + oldFinalY + delta.Y) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(cases == 48) |
| 86 | await | 비동기 완료를 기다립니다: await Check("field_includes_current_static_offsets_and_new_delta", () => { var p = Parameters(); var shot = Shot(1 + .02, -1300 + .03, .02, .03, .002, -.003); var result = CManualInspectionCoordinateBridge.EvaluateField(shot, new( |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("field_includes_current_static_offsets_and_new_delta", () => { var p = Parameters(); var shot = Shot(1 + .02, -1300 + .03, .02, .03, .002, -.003); var result = CManualInspectionCoordinateBridge.EvaluateField(shot, … |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shot(1 + .02, -1300 + .03, .02, .03, .002, -.003) |
| 88 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(); |
| 88 | local-declaration | 지역 변수를 선언합니다: var shot = Shot(1 + .02, -1300 + .03, .02, .03, .002, -.003); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters() |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: shot = Shot(1 + .02, -1300 + .03, .02, .03, .002, -.003) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(shot, new(2, 3), new(12, 23), p, new(100, 1000, 5)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(2, 3) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(12, 23) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100, 1000, 5) |
| 89 | local-declaration | 지역 변수를 선언합니다: var result = CManualInspectionCoordinateBridge.EvaluateField(shot, new(2, 3), new(12, 23), p, new(100, 1000, 5)); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: result = CManualInspectionCoordinateBridge.EvaluateField(shot, new(2, 3), new(12, 23), p, new(100, 1000, 5)) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(result.Ok) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(result.ScannerXMm!.Value, 1.03) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(result.ScannerYMm!.Value, .01) |
| 92 | await | 비동기 완료를 기다립니다: await Check("field_rejects_missing_actual_head_width", () => { var p = Parameters(); p.Remove("H01_SCAN_FIELD_WIDTH_X"); True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(0, -1000, 0, 0), new(0, 0), new(1, 1), p, new(100, |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("field_rejects_missing_actual_head_width", () => { var p = Parameters(); p.Remove("H01_SCAN_FIELD_WIDTH_X"); True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(0, -1000, 0, 0), new(0, 0), new(1, 1), p, new(… |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Remove("H01_SCAN_FIELD_WIDTH_X") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(0, -1000, 0, 0), new(0, 0), new(1, 1), p, new(100, 1000, 5)).Ok) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(Shot(0, -1000, 0, 0), new(0, 0), new(1, 1), p, new(100, 1000, 5)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shot(0, -1000, 0, 0) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100, 1000, 5) |
| 94 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(); |
| 94 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters() |
| 96 | await | 비동기 완료를 기다립니다: await Check("field_rejects_stationary_offset_and_negative_scale", () => { var p = Parameters(); True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(3, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)).Ok); p["REVIEW |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("field_rejects_stationary_offset_and_negative_scale", () => { var p = Parameters(); True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(3, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)).Ok); p["RE… |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters() |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(3, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)).Ok) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(Shot(3, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shot(3, -1000, 0, 0) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100, 1000, 5) |
| 98 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(); |
| 98 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters() |
| 99 | assignment | 값을 대상에 대입합니다: p["REVIEW_OFFSET_SCALE"] = "-1" |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(0, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)).Ok) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(Shot(0, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shot(0, -1000, 0, 0) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100, 1000, 5) |
| 101 | await | 비동기 완료를 기다립니다: await Check("field_uses_smaller_user_or_actual_width", () => { var p = Parameters(); p["H01_SCAN_FIELD_WIDTH_X"] = "2"; True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(1.01, -1000, 0, 0), new(0, 0), new(0, 0), p, new(10 |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("field_uses_smaller_user_or_actual_width", () => { var p = Parameters(); p["H01_SCAN_FIELD_WIDTH_X"] = "2"; True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(1.01, -1000, 0, 0), new(0, 0), new(0, 0), p, ne… |
| 103 | assignment | 값을 대상에 대입합니다: p["H01_SCAN_FIELD_WIDTH_X"] = "2" |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Parameters() |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!CManualInspectionCoordinateBridge.EvaluateField(Shot(1.01, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)).Ok) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(Shot(1.01, -1000, 0, 0), new(0, 0), new(0, 0), p, new(100, 1000, 5)) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Shot(1.01, -1000, 0, 0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100, 1000, 5) |
| 103 | local-declaration | 지역 변수를 선언합니다: var p = Parameters(); |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: p = Parameters() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Environment.GetEnvironmentVariable("A3_MANUAL_QA_PARAMETERS") |
| 105 | local-declaration | 지역 변수를 선언합니다: var optionalParameters = Environment.GetEnvironmentVariable("A3_MANUAL_QA_PARAMETERS"); |
| 105 | variable-initializer | 변수의 초기값을 지정합니다: optionalParameters = Environment.GetEnvironmentVariable("A3_MANUAL_QA_PARAMETERS") |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(optionalParameters) |
| 106 | await | 비동기 완료를 기다립니다: await Check("optional_source_plan_stationary_field_matches_independent_encoder_model", () => { var p = JsonSerializer.Deserialize<Dictionary<string, string>>(File.ReadAllText(optionalParameters))!; var plan = CShotCoordinatePlanBu |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("optional_source_plan_stationary_field_matches_independent_encoder_model", () => { var p = JsonSerializer.Deserialize<Dictionary<string, string>>(File.ReadAllText(optionalParameters))!; var plan = CShotCoordinatePl… |
| 106 | if | 조건에 따라 분기합니다: if (!string.IsNullOrWhiteSpace(optionalParameters)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<Dictionary<string, string>>(File.ReadAllText(optionalParameters)) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.ReadAllText(optionalParameters) |
| 108 | local-declaration | 지역 변수를 선언합니다: var p = JsonSerializer.Deserialize<Dictionary<string, string>>(File.ReadAllText(optionalParameters))!; |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: p = JsonSerializer.Deserialize<Dictionary<string, string>>(File.ReadAllText(optionalParameters))! |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CShotCoordinatePlanBuilder.Build(p) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(ST_HEAD_SHOT_POINT Point, ST_MANUAL_FIELD_RESULT Field)>() |
| 109 | local-declaration | 지역 변수를 선언합니다: var plan = CShotCoordinatePlanBuilder.Build(p); |
| 109 | local-declaration | 지역 변수를 선언합니다: var outputs = new List<(ST_HEAD_SHOT_POINT Point, ST_MANUAL_FIELD_RESULT Field)>(); |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: plan = CShotCoordinatePlanBuilder.Build(p) |
| 109 | variable-initializer | 변수의 초기값을 지정합니다: outputs = new List<(ST_HEAD_SHOT_POINT Point, ST_MANUAL_FIELD_RESULT Field)>() |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeShotMaskingPlan.Build(p) |
| 110 | local-declaration | 지역 변수를 선언합니다: var masking = CRecipeShotMaskingPlan.Build(p); |
| 110 | variable-initializer | 변수의 초기값을 지정합니다: masking = CRecipeShotMaskingPlan.Build(p) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.Shots.Where(s => s.HeadNo > 0) |
| 111 | foreach | 컬렉션 요소를 순회합니다: foreach (var shot in plan.Shots.Where(s => s.HeadNo > 0)) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX) |
| 113 | local-declaration | 지역 변수를 선언합니다: var prefix = $"CELL{shot.CellNo}_{CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX)}_REVIEW_OFFSET_"; |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"CELL{shot.CellNo}_{CReviewShotNameFormatter.ToMatrixName(shot.CellShotNo, shot.GroupCountX)}_REVIEW_OFFSET_" |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.TryGetValue(prefix + "X", out var sx) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(sx, CultureInfo.InvariantCulture) |
| 114 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.TryGetValue(prefix + "X", out var sx) ? double.Parse(sx, CultureInfo.InvariantCulture) : 0 |
| 114 | local-declaration | 지역 변수를 선언합니다: var x = p.TryGetValue(prefix + "X", out var sx) ? double.Parse(sx, CultureInfo.InvariantCulture) : 0; |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: x = p.TryGetValue(prefix + "X", out var sx) ? double.Parse(sx, CultureInfo.InvariantCulture) : 0 |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.TryGetValue(prefix + "Y", out var sy) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(sy, CultureInfo.InvariantCulture) |
| 115 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.TryGetValue(prefix + "Y", out var sy) ? double.Parse(sy, CultureInfo.InvariantCulture) : 0 |
| 115 | local-declaration | 지역 변수를 선언합니다: var y = p.TryGetValue(prefix + "Y", out var sy) ? double.Parse(sy, CultureInfo.InvariantCulture) : 0; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: y = p.TryGetValue(prefix + "Y", out var sy) ? double.Parse(sy, CultureInfo.InvariantCulture) : 0 |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.ToDesign(p, shot.HeadNo, x, y, CReviewOffsetData.IsDesignCoordinate(p, prefix)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewOffsetData.IsDesignCoordinate(p, prefix) |
| 116 | local-declaration | 지역 변수를 선언합니다: var design = CReviewOffsetData.ToDesign(p, shot.HeadNo, x, y, CReviewOffsetData.IsDesignCoordinate(p, prefix)); |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: design = CReviewOffsetData.ToDesign(p, shot.HeadNo, x, y, CReviewOffsetData.IsDesignCoordinate(p, prefix)) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(design.X * 1000, design.Y * 1000) |
| 117 | local-declaration | 지역 변수를 선언합니다: var value = new ST_MANUAL_OFFSET(design.X * 1000, design.Y * 1000); |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: value = new ST_MANUAL_OFFSET(design.X * 1000, design.Y * 1000) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(p[$"H{shot.HeadNo:00}_SCAN_FIELD_WIDTH_X"], CultureInfo.InvariantCulture) |
| 118 | local-declaration | 지역 변수를 선언합니다: var width = double.Parse(p[$"H{shot.HeadNo:00}_SCAN_FIELD_WIDTH_X"], CultureInfo.InvariantCulture); |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: width = double.Parse(p[$"H{shot.HeadNo:00}_SCAN_FIELD_WIDTH_X"], CultureInfo.InvariantCulture) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.EvaluateField(shot, value, value, p, new(100, 1000, width)) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(100, 1000, width) |
| 119 | local-declaration | 지역 변수를 선언합니다: var actual = CManualInspectionCoordinateBridge.EvaluateField(shot, value, value, p, new(100, 1000, width)); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: actual = CManualInspectionCoordinateBridge.EvaluateField(shot, value, value, p, new(100, 1000, width)) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOn(p, $"H{shot.HeadNo:00}_SCANNER_X_FLIP") |
| 120 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOn(p, $"H{shot.HeadNo:00}_SCANNER_X_FLIP") ? 1 : 0 |
| 120 | local-declaration | 지역 변수를 선언합니다: var flags = (IsOn(p, $"H{shot.HeadNo:00}_SCANNER_X_FLIP") ? 1 : 0) &#124; (IsOn(p, $"H{shot.HeadNo:00}_SCANNER_Y_FLIP") ? 2 : 0) &#124; (IsOn(p, $"H{shot.HeadNo:00}_SCANNER_XY_FLIP") ? 4 : 0); |
| 120 | variable-initializer | 변수의 초기값을 지정합니다: flags = (IsOn(p, $"H{shot.HeadNo:00}_SCANNER_X_FLIP") ? 1 : 0) &#124; (IsOn(p, $"H{shot.HeadNo:00}_SCANNER_Y_FLIP") ? 2 : 0) &#124; (IsOn(p, $"H{shot.HeadNo:00}_SCANNER_XY_FLIP") ? 4 : 0) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOn(p, $"H{shot.HeadNo:00}_SCANNER_Y_FLIP") |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IsOn(p, $"H{shot.HeadNo:00}_SCANNER_XY_FLIP") |
| 121 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOn(p, $"H{shot.HeadNo:00}_SCANNER_Y_FLIP") ? 2 : 0 |
| 121 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsOn(p, $"H{shot.HeadNo:00}_SCANNER_XY_FLIP") ? 4 : 0 |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.TryGetValue($"H{shot.HeadNo:00}_ENCODER_SCALE", out var hs) |
| 122 | conditional-expression | 조건에 따라 결과식을 선택합니다: p.TryGetValue($"H{shot.HeadNo:00}_ENCODER_SCALE", out var hs) ? double.Parse(hs, CultureInfo.InvariantCulture) : plan.EncoderScale |
| 122 | local-declaration | 지역 변수를 선언합니다: var headScale = p.TryGetValue($"H{shot.HeadNo:00}_ENCODER_SCALE", out var hs) ? double.Parse(hs, CultureInfo.InvariantCulture) : plan.EncoderScale; |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: headScale = p.TryGetValue($"H{shot.HeadNo:00}_ENCODER_SCALE", out var hs) ? double.Parse(hs, CultureInfo.InvariantCulture) : plan.EncoderScale |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(hs, CultureInfo.InvariantCulture) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Flip(0, -shot.EncoderWaitPosition / Math.Abs(headScale), flags) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(headScale) |
| 124 | local-declaration | 지역 변수를 선언합니다: var following = Flip(0, -shot.EncoderWaitPosition / Math.Abs(headScale), flags); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: following = Flip(0, -shot.EncoderWaitPosition / Math.Abs(headScale), flags) |
| 125 | local-declaration | 지역 변수를 선언합니다: var expectedX = shot.ScannerGx - following.X; |
| 125 | local-declaration | 지역 변수를 선언합니다: var expectedY = shot.ScannerGy - following.Y; |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: expectedX = shot.ScannerGx - following.X |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: expectedY = shot.ScannerGy - following.Y |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.ScannerXMm!.Value, expectedX) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.ScannerYMm!.Value, expectedY) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.Ok == (Math.Abs(expectedX) <= width / 2 && Math.Abs(expectedY) <= width / 2)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(expectedX) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(expectedY) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Add((shot, actual)) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Where(o => !masking.EvaluateShot(o.Point).ShouldSkipLaser).ToArray() |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Where(o => !masking.EvaluateShot(o.Point).ShouldSkipLaser) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: masking.EvaluateShot(o.Point) |
| 130 | local-declaration | 지역 변수를 선언합니다: var executable = outputs.Where(o => !masking.EvaluateShot(o.Point).ShouldSkipLaser).ToArray(); |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: executable = outputs.Where(o => !masking.EvaluateShot(o.Point).ShouldSkipLaser).ToArray() |
| 131 | assignment | 값을 대상에 대입합니다: OptionalSourcePlan = new { shots = plan.Shots.Count, evaluated = outputs.Count, cells = plan.CellCount, outside = outputs.Count(o => !o.Field.Ok), maxStationaryAbsXmm = outputs.Max(o => Math.Abs(o.Field.ScannerXMm ?? 0)), maxStati |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Count(o => !o.Field.Ok) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Max(o => Math.Abs(o.Field.ScannerXMm ?? 0)) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(o.Field.ScannerXMm ?? 0) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Max(o => Math.Abs(o.Field.ScannerYMm ?? 0)) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(o.Field.ScannerYMm ?? 0) |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: executable.Count(o => !o.Field.Ok) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Where(o => !o.Field.Ok).Take(12).Select(o => o.Point.ShotKey).ToArray() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Where(o => !o.Field.Ok).Take(12).Select(o => o.Point.ShotKey) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Where(o => !o.Field.Ok).Take(12) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outputs.Where(o => !o.Field.Ok) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(outputs.Count > 0) |
| 141 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_initial_empty_revision_writes_exact_design_values", async () => { var f = Fixture(); var source = Source(f.Root, "one"); var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.25, -2.5), source); var a |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_initial_empty_revision_writes_exact_design_values", async () => { var f = Fixture(); var source = Source(f.Root, "one"); var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.25, -2.5), source); v… |
| 143 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.25, -2.5), source) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "one") |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", "", Rows(1.25, -2.5), source) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1.25, -2.5) |
| 143 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 143 | local-declaration | 지역 변수를 선언합니다: var source = Source(f.Root, "one"); |
| 143 | local-declaration | 지역 변수를 선언합니다: var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.25, -2.5), source); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: source = Source(f.Root, "one") |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.25, -2.5), source) |
| 144 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.FilePath == saved.FilePath && actual.Rows.Single().IsDesignCoordinate) |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: actual.Rows.Single() |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.Rows[0].ReviewOffsetX, .00125) |
| 144 | local-declaration | 지역 변수를 선언합니다: var actual = await f.Store.LoadLatest("QA"); |
| 144 | variable-initializer | 변수의 초기값을 지정합니다: actual = await f.Store.LoadLatest("QA") |
| 145 | await | 비동기 완료를 기다립니다: await f.Store.FindSourceApplication("QA", source) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(await f.Store.FindSourceApplication("QA", source) is not null) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.FindSourceApplication("QA", source) |
| 147 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_stale_expected_path_never_overwrites_new_revision", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); var newer = await f.Store.SaveNew("QA", Rows(2, 2)); await ThrowsAsync |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_stale_expected_path_never_overwrites_new_revision", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); var newer = await f.Store.SaveNew("QA", Rows(2, 2)); await ThrowsA… |
| 149 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(0, 0)) |
| 149 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(2, 2)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(0, 0)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(0, 0) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(2, 2)) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 149 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 149 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNew("QA", Rows(0, 0)); |
| 149 | local-declaration | 지역 변수를 선언합니다: var newer = await f.Store.SaveNew("QA", Rows(2, 2)); |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNew("QA", Rows(0, 0)) |
| 149 | variable-initializer | 변수의 초기값을 지정합니다: newer = await f.Store.SaveNew("QA", Rows(2, 2)) |
| 150 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(3, 3), Source(f.Root, "stale"))) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(3, 3), Source(f.Root, "stale"))) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(3, 3), Source(f.Root, "stale")) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(3, 3) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "stale") |
| 151 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(actual.FilePath == newer.FilePath && ActiveCount(newer) == 2) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(newer) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.Rows[0].ReviewOffsetX, .002) |
| 151 | local-declaration | 지역 변수를 선언합니다: var actual = await f.Store.LoadLatest("QA"); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: actual = await f.Store.LoadLatest("QA") |
| 153 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_empty_expected_rejected_if_active_exists", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Source |
| 153 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(0, 0)) |
| 153 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Source(f.Root, "empty"))) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_empty_expected_rejected_if_active_exists", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), So… |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(0, 0)) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(0, 0) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Source(f.Root, "empty"))) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Source(f.Root, "empty")) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "empty") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ActiveCount(first) == 1) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(first) |
| 153 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 153 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNew("QA", Rows(0, 0)); |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 153 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNew("QA", Rows(0, 0)) |
| 154 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_same_source_duplicate_blocked_across_days", async () => { var f = Fixture(); var source = Source(f.Root, "same"); var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source); var nextDay = new  |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_same_source_duplicate_blocked_across_days", async () => { var f = Fixture(); var source = Source(f.Root, "same"); var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source); var nextDay = … |
| 156 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "same") |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 156 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 156 | local-declaration | 지역 변수를 선언합니다: var source = Source(f.Root, "same"); |
| 156 | local-declaration | 지역 변수를 선언합니다: var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source); |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: source = Source(f.Root, "same") |
| 156 | variable-initializer | 변수의 초기값을 지정합니다: saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(1)) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "Config") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FixedTime.AddDays(1) |
| 157 | local-declaration | 지역 변수를 선언합니다: var nextDay = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(1)); |
| 157 | variable-initializer | 변수의 초기값을 지정합니다: nextDay = new CReviewOffsetFile(Path.Combine(f.Root, "Config"), () => FixedTime.AddDays(1)) |
| 158 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => nextDay.SaveNewIfUnchanged("QA", saved.FilePath, Rows(2, 2), source)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => nextDay.SaveNewIfUnchanged("QA", saved.FilePath, Rows(2, 2), source)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nextDay.SaveNewIfUnchanged("QA", saved.FilePath, Rows(2, 2), source) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(ActiveCount(saved) == 1) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(saved) |
| 160 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_missing_source_does_not_create_revision", async () => { var f = Fixture(); await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Path.Combine(f.Root, "missing.csv"))); True(!Directory.Exist |
| 160 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Path.Combine(f.Root, "missing.csv"))) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_missing_source_does_not_create_revision", async () => { var f = Fixture(); await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Path.Combine(f.Root, "missing.csv"))); True(!Directory.E… |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Path.Combine(f.Root, "missing.csv"))) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), Path.Combine(f.Root, "missing.csv")) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(f.Root, "missing.csv") |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!Directory.Exists(f.Store.RootPath)) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(f.Store.RootPath) |
| 160 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 160 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 161 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_cancelled_token_has_no_files", async () => { var f = Fixture(); var source = Source(f.Root, "cancel"); using var c = new CancellationTokenSource(); c.Cancel(); await ThrowsAsync(() => f.Store.SaveNewIfUnchang |
| 161 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source, c.Token)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_cancelled_token_has_no_files", async () => { var f = Fixture(); var source = Source(f.Root, "cancel"); using var c = new CancellationTokenSource(); c.Cancel(); await ThrowsAsync(() => f.Store.SaveNewIfUnc… |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "cancel") |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: c.Cancel() |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source, c.Token)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", "", Rows(1, 1), source, c.Token) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!Directory.Exists(f.Store.RootPath)) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.Exists(f.Store.RootPath) |
| 161 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 161 | local-declaration | 지역 변수를 선언합니다: var source = Source(f.Root, "cancel"); |
| 161 | using-declaration | 정리할 자원을 선언합니다: using var c = new CancellationTokenSource(); |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: source = Source(f.Root, "cancel") |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: c = new CancellationTokenSource() |
| 162 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_invalid_rows_never_remove_previous_revision", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath, new |
| 162 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_invalid_rows_never_remove_previous_revision", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath,… |
| 164 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(0, 0)) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(0, 0)) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(0, 0) |
| 164 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 164 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNew("QA", Rows(0, 0)); |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 164 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNew("QA", Rows(0, 0)) |
| 165 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath, new[] { new ST_REVIEW_OFFSET_ROW(1, "A1", double.NaN, 0) }, Source(f.Root, "invalid"))) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath, new[] { new ST_REVIEW_OFFSET_ROW(1, "A1", double.NaN, 0) }, Source(f.Root, "invalid"))) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", first.FilePath, new[] { new ST_REVIEW_OFFSET_ROW(1, "A1", double.NaN, 0) }, Source(f.Root, "invalid")) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_OFFSET_ROW(1, "A1", double.NaN, 0) |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "invalid") |
| 166 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Store.LoadLatest("QA")).FilePath == first.FilePath && ActiveCount(first) == 1) |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 166 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(first) |
| 168 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_history_failure_removes_only_new_offset", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); var directory = Path.GetDirectoryName(first.FilePath)!; File.WriteAllText(Path.C |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_history_failure_removes_only_new_offset", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); var directory = Path.GetDirectoryName(first.FilePath)!; File.WriteAllText(Pa… |
| 170 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(0, 0)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(0, 0)) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(0, 0) |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(first.FilePath) |
| 170 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 170 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNew("QA", Rows(0, 0)); |
| 170 | local-declaration | 지역 변수를 선언합니다: var directory = Path.GetDirectoryName(first.FilePath)!; |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNew("QA", Rows(0, 0)) |
| 170 | variable-initializer | 변수의 초기값을 지정합니다: directory = Path.GetDirectoryName(first.FilePath)! |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(directory, "_apply"), "synthetic blocked directory") |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "_apply") |
| 172 | await | 비동기 완료를 기다립니다: await ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(1, 1), Source(f.Root, "history-error"))) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ThrowsAsync(() => f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(1, 1), Source(f.Root, "history-error"))) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(1, 1), Source(f.Root, "history-error")) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "history-error") |
| 173 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True((await f.Store.LoadLatest("QA")).FilePath == first.FilePath && ActiveCount(first) == 1) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(first) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!Directory.EnumerateFiles(directory, "*.tmp", SearchOption.AllDirectories).Any()) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, "*.tmp", SearchOption.AllDirectories).Any() |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(directory, "*.tmp", SearchOption.AllDirectories) |
| 176 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_same_instance_concurrent_compare_allows_one_writer", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); var s1 = Source(f.Root, "parallel1"); var s2 = Source(f.Root, "parall |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_same_instance_concurrent_compare_allows_one_writer", async () => { var f = Fixture(); var first = await f.Store.SaveNew("QA", Rows(0, 0)); var s1 = Source(f.Root, "parallel1"); var s2 = Source(f.Root, "pa… |
| 178 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(0, 0)) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(0, 0)) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(0, 0) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "parallel1") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "parallel2") |
| 178 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 178 | local-declaration | 지역 변수를 선언합니다: var first = await f.Store.SaveNew("QA", Rows(0, 0)); |
| 178 | local-declaration | 지역 변수를 선언합니다: var s1 = Source(f.Root, "parallel1"); |
| 178 | local-declaration | 지역 변수를 선언합니다: var s2 = Source(f.Root, "parallel2"); |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: first = await f.Store.SaveNew("QA", Rows(0, 0)) |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: s1 = Source(f.Root, "parallel1") |
| 178 | variable-initializer | 변수의 초기값을 지정합니다: s2 = Source(f.Root, "parallel2") |
| 179 | await | 비동기 완료를 기다립니다: await Task.WhenAll(new[] { s1, s2 }.Select((source, i) => Task.Run(async () => { try { await f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source); return true; } catch (InvalidOperationException) { return f |
| 179 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(new[] { s1, s2 }.Select((source, i) => Task.Run(async () => { try { await f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source); return true; } catch (InvalidOperationException) { retu… |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { s1, s2 }.Select((source, i) => Task.Run(async () => { try { await f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source); return true; } catch (InvalidOperationException) { return false; } }… |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { try { await f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source); return true; } catch (InvalidOperationException) { return false; } }) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(i + 1, i + 1) |
| 179 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 179 | local-declaration | 지역 변수를 선언합니다: var outcomes = await Task.WhenAll(new[] { s1, s2 }.Select((source, i) => Task.Run(async () => { try { await f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source); return true; } catch (InvalidOperationExcept |
| 179 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 179 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 179 | try | 예외 처리 범위입니다: try |
| 179 | variable-initializer | 변수의 초기값을 지정합니다: outcomes = await Task.WhenAll(new[] { s1, s2 }.Select((source, i) => Task.Run(async () => { try { await f.Store.SaveNewIfUnchanged("QA", first.FilePath, Rows(i + 1, i + 1), source); return true; } catch (InvalidOperationException) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(outcomes.Count(x => x) == 1 && ActiveCount(first) == 2) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: outcomes.Count(x => x) |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(first) |
| 182 | await | 비동기 완료를 기다립니다: await CheckAsync("cas_returned_values_equal_persisted_fractional_um", async () => { var f = Fixture(); var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.234567, -2.345678), Source(f.Root, "fractional")); var actual = a |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("cas_returned_values_equal_persisted_fractional_um", async () => { var f = Fixture(); var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.234567, -2.345678), Source(f.Root, "fractional")); var actual… |
| 184 | await | 비동기 완료를 기다립니다: await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.234567, -2.345678), Source(f.Root, "fractional")) |
| 184 | await | 비동기 완료를 기다립니다: await f.Store.LoadLatest("QA") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNewIfUnchanged("QA", "", Rows(1.234567, -2.345678), Source(f.Root, "fractional")) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1.234567, -2.345678) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Source(f.Root, "fractional") |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.LoadLatest("QA") |
| 184 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 184 | local-declaration | 지역 변수를 선언합니다: var saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.234567, -2.345678), Source(f.Root, "fractional")); |
| 184 | local-declaration | 지역 변수를 선언합니다: var actual = await f.Store.LoadLatest("QA"); |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: saved = await f.Store.SaveNewIfUnchanged("QA", "", Rows(1.234567, -2.345678), Source(f.Root, "fractional")) |
| 184 | variable-initializer | 변수의 초기값을 지정합니다: actual = await f.Store.LoadLatest("QA") |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.Rows[0].ReviewOffsetX * 1000, 1.235) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(actual.Rows[0].ReviewOffsetY * 1000, -2.346) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(saved.Rows[0].ReviewOffsetX, actual.Rows[0].ReviewOffsetX, 1e-12) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Near(saved.Rows[0].ReviewOffsetY, actual.Rows[0].ReviewOffsetY, 1e-12) |
| 188 | await | 비동기 완료를 기다립니다: await CheckAsync("legacy_save_still_creates_new_files_without_source", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(1, 1)); var b = await f.Store.SaveNew("QA", Rows(2, 2)); True(a.FilePath != b.FilePat |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync("legacy_save_still_creates_new_files_without_source", async () => { var f = Fixture(); var a = await f.Store.SaveNew("QA", Rows(1, 1)); var b = await f.Store.SaveNew("QA", Rows(2, 2)); True(a.FilePath != b.Fil… |
| 190 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(1, 1)) |
| 190 | await | 비동기 완료를 기다립니다: await f.Store.SaveNew("QA", Rows(2, 2)) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Fixture() |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(1, 1)) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(1, 1) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.SaveNew("QA", Rows(2, 2)) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rows(2, 2) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(a.FilePath != b.FilePath && ActiveCount(b) == 2) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ActiveCount(b) |
| 190 | local-declaration | 지역 변수를 선언합니다: var f = Fixture(); |
| 190 | local-declaration | 지역 변수를 선언합니다: var a = await f.Store.SaveNew("QA", Rows(1, 1)); |
| 190 | local-declaration | 지역 변수를 선언합니다: var b = await f.Store.SaveNew("QA", Rows(2, 2)); |
| 190 | variable-initializer | 변수의 초기값을 지정합니다: f = Fixture() |
| 190 | variable-initializer | 변수의 초기값을 지정합니다: a = await f.Store.SaveNew("QA", Rows(1, 1)) |
| 190 | variable-initializer | 변수의 초기값을 지정합니다: b = await f.Store.SaveNew("QA", Rows(2, 2)) |
| 191 | await | 비동기 완료를 기다립니다: await f.Store.RollbackLatest("QA", b.FilePath) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: f.Store.RollbackLatest("QA", b.FilePath) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(rolled.Current.FilePath == a.FilePath && File.Exists(rolled.ArchivedFilePath)) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Exists(rolled.ArchivedFilePath) |
| 191 | local-declaration | 지역 변수를 선언합니다: var rolled = await f.Store.RollbackLatest("QA", b.FilePath); |
| 191 | variable-initializer | 변수의 초기값을 지정합니다: rolled = await f.Store.RollbackLatest("QA", b.FilePath) |
| 194 | await | 비동기 완료를 기다립니다: await RunHardeningCases() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunHardeningCases() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(AppContext.BaseDirectory, "bridge-writer-results.json") |
| 195 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length == 2 && args[0] == "--report" ? args[1] : Path.Combine(AppContext.BaseDirectory, "bridge-writer-results.json") |
| 195 | local-declaration | 지역 변수를 선언합니다: var output = args.Length == 2 && args[0] == "--report" ? args[1] : Path.Combine(AppContext.BaseDirectory, "bridge-writer-results.json"); |
| 195 | variable-initializer | 변수의 초기값을 지정합니다: output = args.Length == 2 && args[0] == "--report" ? args[1] : Path.Combine(AppContext.BaseDirectory, "bridge-writer-results.json") |
| 196 | local-declaration | 지역 변수를 선언합니다: var result = new { schemaVersion = "a3-manual-inspection-bridge-writer-tests/1", passed = Failed == 0, count = Results.Count, failed = Failed, tests = Results, optionalSourcePlan = OptionalSourcePlan, scope = "New production coord |
| 196 | variable-initializer | 변수의 초기값을 지정합니다: result = new { schemaVersion = "a3-manual-inspection-bridge-writer-tests/1", passed = Failed == 0, count = Results.Count, failed = Failed, tests = Results, optionalSourcePlan = OptionalSourcePlan, scope = "New production coordinat |
| 198 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(output))!) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(output)) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(output) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(output, JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true }) + Environment.NewLine) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true }) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"Bridge/writer tests: {Results.Count - Failed}/{Results.Count} passed. Report: {output}") |
| 199 | conditional-expression | 조건에 따라 결과식을 선택합니다: Failed == 0 ? 0 : 1 |
| 199 | return | 호출자에게 값 또는 제어를 반환합니다: return Failed == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Main"]
 N0["L18 if"]
 M -->|포함| N0
 N1["L28 for"]
 M -->|포함| N1
 N2["L28 for"]
 M -->|포함| N2
 N3["L28 foreach"]
 M -->|포함| N3
 N4["L47 for"]
 M -->|포함| N4
 N5["L47 foreach"]
 M -->|포함| N5
 N6["L51 if"]
 N4 -->|포함| N6
 N7["L51 if"]
 N4 -->|포함| N7
 N8["L51 if"]
 N4 -->|포함| N8
 N9["L74 for"]
 M -->|포함| N9
 N10["L74 foreach"]
 M -->|포함| N10
 N11["L74 foreach"]
 M -->|포함| N11
 N12["L106 if"]
 M -->|포함| N12
 N13["L111 foreach"]
 N12 -->|포함| N13
 N14["L179 catch"]
 M -->|포함| N14
 N15["L179 try"]
 M -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Parameters` · L202–203

[tests/ManualInspection/BridgeWriterHarness/Program.cs:202–203](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L202-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, string> Program.Parameters(int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, string> |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| flags | int | None | True / 0 |
| direction | int | None | True / -1 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 202 | new | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |
| 203 | direction.ToString | resolved | string int.ToString(System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(StringComparer.OrdinalIgnoreCase) { ["H01_SCANNER_X_FLIP"] = (flags & 1) != 0 ? "ON" : "OFF", ["H01_SCANNER_Y_FLIP"] = (flags & 2) != 0 ? "ON" : "OFF", ["H01_SCANNER_XY_FLIP"] = (flags & 4) != 0 ? "ON" : "OFF", ["STA… |
| 203 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_X_FLIP"] = (flags & 1) != 0 ? "ON" : "OFF" |
| 203 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_Y_FLIP"] = (flags & 2) != 0 ? "ON" : "OFF" |
| 203 | assignment | 값을 대상에 대입합니다: ["H01_SCANNER_XY_FLIP"] = (flags & 4) != 0 ? "ON" : "OFF" |
| 203 | assignment | 값을 대상에 대입합니다: ["STAGE_SCAN_DIRECTION_Y"] = direction.ToString(CultureInfo.InvariantCulture) |
| 203 | assignment | 값을 대상에 대입합니다: ["H01_SCAN_FIELD_WIDTH_X"] = "110" |
| 203 | assignment | 값을 대상에 대입합니다: ["REVIEW_OFFSET_SCALE"] = "100" |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: direction.ToString(CultureInfo.InvariantCulture) |
| 203 | conditional-expression | 조건에 따라 결과식을 선택합니다: (flags & 1) != 0 ? "ON" : "OFF" |
| 203 | conditional-expression | 조건에 따라 결과식을 선택합니다: (flags & 2) != 0 ? "ON" : "OFF" |
| 203 | conditional-expression | 조건에 따라 결과식을 선택합니다: (flags & 4) != 0 ? "ON" : "OFF" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Flip` · L204–204

[tests/ManualInspection/BridgeWriterHarness/Program.cs:204–204](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L204-L204)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (double X, double Y) Program.Flip(double, double, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (double X, double Y) |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| x | double | None | False /  |
| y | double | None | False /  |
| flags | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 204 | assignment | 값을 대상에 대입합니다: (x, y) = (y, x) |
| 204 | assignment | 값을 대상에 대입합니다: x = -x |
| 204 | assignment | 값을 대상에 대입합니다: y = -y |
| 204 | if | 조건에 따라 분기합니다: if ((flags & 4) != 0) |
| 204 | if | 조건에 따라 분기합니다: if ((flags & 1) != 0) |
| 204 | if | 조건에 따라 분기합니다: if ((flags & 2) != 0) |
| 204 | return | 호출자에게 값 또는 제어를 반환합니다: return (x, y); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Flip"]
 N0["L204 if"]
 M -->|포함| N0
 N1["L204 if"]
 M -->|포함| N1
 N2["L204 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsOn` · L205–205

[tests/ManualInspection/BridgeWriterHarness/Program.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L205-L205)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.IsOn(System.Collections.Generic.IReadOnlyDictionary<string, string>, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 205 | values.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.TryGetValue(string, out string) |
| 205 | text.Trim().ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 205 | text.Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.TryGetValue(key, out var text) |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Trim().ToUpperInvariant() |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: text.Trim() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Shot` · L206–206

[tests/ManualInspection/BridgeWriterHarness/Program.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L206-L206)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT Program.Shot(double, double, double, double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| gx | double | None | False /  |
| gy | double | None | False /  |
| ox | double | None | False /  |
| oy | double | None | False /  |
| reviewX | double | None | True / 0 |
| reviewY | double | None | True / 0 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 206 | new | resolved | Drilling.Common.Recipe.ST_HEAD_SHOT_POINT.ST_HEAD_SHOT_POINT(int, string, int, int, int, int, int, int, int, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double, double) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1375 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, "CELL1_A1", 1, 1, 1, 0, 0, 1, 1, 0, 0, gx, gy, 0, 0, 0, 0, 0, 0, 0, 0, reviewX, reviewY, 0, 0, 0, 0, ox, oy, 0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Rows` · L207–207

[tests/ManualInspection/BridgeWriterHarness/Program.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L207-L207)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] Program.Rows(double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_OFFSET_ROW[] |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| xUm | double | None | False /  |
| yUm | double | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 207 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 207 | assignment | 값을 대상에 대입합니다: IsDesignCoordinate = true |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, "A1", xUm / 1000, yUm / 1000) { IsDesignCoordinate = true } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Fixture` · L208–208

[tests/ManualInspection/BridgeWriterHarness/Program.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L208-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (string Root, Drilling.File.ReviewOffset.CReviewOffsetFile Store) Program.Fixture() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | (string Root, Drilling.File.ReviewOffset.CReviewOffsetFile Store) |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 208 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 208 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 208 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 208 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 208 | new | resolved | Drilling.File.ReviewOffset.CReviewOffsetFile.CReviewOffsetFile(string, System.Func<System.DateTimeOffset>?) · Drilling.File/ReviewOffset/CReviewOffsetFile.cs:67 |
| 208 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(WorkRoot, Guid.NewGuid().ToString("N")) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(root) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Path.Combine(root, "Config"), () => FixedTime) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root, "Config") |
| 208 | local-declaration | 지역 변수를 선언합니다: var root = Path.Combine(WorkRoot, Guid.NewGuid().ToString("N")); |
| 208 | return | 호출자에게 값 또는 제어를 반환합니다: return (root, new(Path.Combine(root, "Config"), () => FixedTime)); |
| 208 | variable-initializer | 변수의 초기값을 지정합니다: root = Path.Combine(WorkRoot, Guid.NewGuid().ToString("N")) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Source` · L209–209

[tests/ManualInspection/BridgeWriterHarness/Program.cs:209–209](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L209-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.Source(string, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| root | string | None | False /  |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 209 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 209 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 209 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 209 | File.WriteAllText | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(root, "Data", name + ".csv") |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(file)!) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(file) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(file, "Synthetic QA source,not equipment data\n1,2\n") |
| 209 | local-declaration | 지역 변수를 선언합니다: var file = Path.Combine(root, "Data", name + ".csv"); |
| 209 | return | 호출자에게 값 또는 제어를 반환합니다: return file; |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: file = Path.Combine(root, "Data", name + ".csv") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ActiveCount` · L210–210

[tests/ManualInspection/BridgeWriterHarness/Program.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L210-L210)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.ActiveCount(Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| file | Drilling.Common.Review.ST_REVIEW_OFFSET_FILE_DATA | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 210 | Directory.EnumerateFiles(Path.GetDirectoryName(file.FilePath)!, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly).Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 210 | Directory.EnumerateFiles | resolved | System.Collections.Generic.IEnumerable<string> System.IO.Directory.EnumerateFiles(string, string, System.IO.SearchOption) |
| 210 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.GetDirectoryName(file.FilePath)!, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly).Count() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.EnumerateFiles(Path.GetDirectoryName(file.FilePath)!, "*_reviewoffset.csv", SearchOption.TopDirectoryOnly) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(file.FilePath) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Near` · L211–211

[tests/ManualInspection/BridgeWriterHarness/Program.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L211-L211)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Near(double, double, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| actual | double | None | False /  |
| expected | double | None | False /  |
| tolerance | double | None | True / 1E-08 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 211 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 211 | Math.Abs | resolved | double System.Math.Abs(double) |
| 211 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(actual) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(actual - expected) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Expected {expected:R}, actual {actual:R}") |
| 211 | if | 조건에 따라 분기합니다: if (!double.IsFinite(actual) &#124;&#124; Math.Abs(actual - expected) > tolerance) |
| 211 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Expected {expected:R}, actual {actual:R}"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Near"]
 N0["L211 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `True` · L212–212

[tests/ManualInspection/BridgeWriterHarness/Program.cs:212–212](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L212-L212)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.True(bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| condition | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 212 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Assertion failed") |
| 212 | if | 조건에 따라 분기합니다: if (!condition) |
| 212 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Assertion failed"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["True"]
 N0["L212 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Throws` · L213–213

[tests/ManualInspection/BridgeWriterHarness/Program.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L213-L213)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Throws(System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Action | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 213 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 213 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 213 | assignment | 값을 대상에 대입합니다: failed = true |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Expected rejection") |
| 213 | catch | 지정 예외를 처리합니다: catch  |
| 213 | if | 조건에 따라 분기합니다: if (!failed) |
| 213 | local-declaration | 지역 변수를 선언합니다: var failed = false; |
| 213 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Expected rejection"); |
| 213 | try | 예외 처리 범위입니다: try |
| 213 | variable-initializer | 변수의 초기값을 지정합니다: failed = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Throws"]
 N0["L213 catch"]
 M -->|포함| N0
 N1["L213 if"]
 M -->|포함| N1
 N2["L213 try"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ThrowsAsync` · L214–214

[tests/ManualInspection/BridgeWriterHarness/Program.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L214-L214)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.ThrowsAsync(System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 214 | action | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 214 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 214 | assignment | 값을 대상에 대입합니다: failed = true |
| 214 | await | 비동기 완료를 기다립니다: await action() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Expected rejection") |
| 214 | catch | 지정 예외를 처리합니다: catch  |
| 214 | if | 조건에 따라 분기합니다: if (!failed) |
| 214 | local-declaration | 지역 변수를 선언합니다: var failed = false; |
| 214 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Expected rejection"); |
| 214 | try | 예외 처리 범위입니다: try |
| 214 | variable-initializer | 변수의 초기값을 지정합니다: failed = false |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ThrowsAsync"]
 N0["L214 catch"]
 M -->|포함| N0
 N1["L214 if"]
 M -->|포함| N1
 N2["L214 try"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Check` · L215–215

[tests/ManualInspection/BridgeWriterHarness/Program.cs:215–215](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L215-L215)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.Check(string, System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| body | System.Action | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 215 | CheckAsync | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | body | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckAsync(name, () => { body(); return Task.CompletedTask; }) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body() |
| 215 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckAsync` · L216–216

[tests/ManualInspection/BridgeWriterHarness/Program.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/BridgeWriterHarness/Program.cs#L216-L216)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Program.CheckAsync(string, System.Func<System.Threading.Tasks.Task>) |
| 접근/수식자 | Private / private, static, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/BridgeWriterHarness/Program.cs:201:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| body | System.Func<System.Threading.Tasks.Task> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 216 | body | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 216 | Results.Add | unresolved | None |
| 216 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 216 | Results.Add | unresolved | None |
| 216 | e.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 216 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 216 | await | 비동기 완료를 기다립니다: await body() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: body() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new { name, passed = true }) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("PASS " + name) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new { name, passed = false, error = e.ToString() }) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.ToString() |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("FAIL " + name + ": " + e.Message) |
| 216 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 216 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckAsync"]
 N0["L216 catch"]
 M -->|포함| N0
 N1["L216 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/BridgeWriterHarness/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
