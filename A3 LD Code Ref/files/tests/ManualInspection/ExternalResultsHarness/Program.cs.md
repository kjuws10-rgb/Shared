# tests/ManualInspection/ExternalResultsHarness/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 6f5148a81a72ded2daf197c2f43bc170bf6e8bb50b604a4d3fc111a0ce06d37b |
| 파일 분류 | code |
| 원본 크기/행 | 9,388 bytes / 79 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/2c76ada55e42e24d5c5c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 5–79 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Start | FieldDeclaration | L7–7 | System.DateTimeOffset Program.Start |
| Frame | FieldDeclaration | L8–8 | Drilling.Common.Review.ST_MANUAL_RESULT_FRAME Program.Frame |
| Results | FieldDeclaration | L9–9 | System.Collections.Generic.List<object> Program.Results |
| Failed | FieldDeclaration | L10–10 | int Program.Failed |
| Target | MethodDeclaration | L11–12 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Program.Target(int, int, int) |
| Row | MethodDeclaration | L13–15 | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Program.Row(int, int, int, string, string, int) |
| File | MethodDeclaration | L16–18 | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Program.File(string, params Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW[]) |
| Merge | MethodDeclaration | L19–20 | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Program.Merge(params Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA[]) |
| True | MethodDeclaration | L21–21 | void Program.True(bool) |
| Check | MethodDeclaration | L22–26 | void Program.Check(string, System.Action) |
| Main | MethodDeclaration | L27–76 | int Program.Main(string[]) |
| VendorAssemblies | MethodDeclaration | L77–78 | string[] Program.VendorAssemblies() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `Start` · L7–7

[tests/ManualInspection/ExternalResultsHarness/Program.cs:7–7](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L7-L7)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Program.Start |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 7 | DateTimeOffset.Parse | resolved | System.DateTimeOffset System.DateTimeOffset.Parse(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DateTimeOffset.Parse("2026-11-20T10:00:00+09:00") |
| 7 | variable-initializer | 변수의 초기값을 지정합니다: Start = DateTimeOffset.Parse("2026-11-20T10:00:00+09:00") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Frame` · L8–8

[tests/ManualInspection/ExternalResultsHarness/Program.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_MANUAL_RESULT_FRAME Program.Frame |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | Drilling.Common.Review.ST_MANUAL_RESULT_FRAME |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | new | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("R", "GLASS-1", Start, 1, 2, false) |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: Frame = new("R", "GLASS-1", Start, 1, 2, false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Results` · L9–9

[tests/ManualInspection/ExternalResultsHarness/Program.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.Results |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: Results = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Failed` · L10–10

[tests/ManualInspection/ExternalResultsHarness/Program.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Failed |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Target` · L11–12

[tests/ManualInspection/ExternalResultsHarness/Program.cs:11–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L11-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT Program.Target(int, int, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_PLAN_POINT |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | int | None | True / 1 |
| cell | int | None | True / 1 |
| beam | int | None | True / 11 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | new | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT.ST_REVIEW_PLAN_POINT(int, string, int, int, int, int, int, bool, double, double, double, double, double, double, Drilling.Common.Review.EN_REVIEW_POINT_STATE, string) · Drilling.Common/Review/CReviewManager.cs:4041 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | assignment | 값을 대상에 대입합니다: BeamNo = beam |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(shot, $"CELL{cell}_SHOT{shot}", 1, cell, shot, 20, 20, true, shot, 2, 1, 2, 0, 0, EN_REVIEW_POINT_STATE.Ready, "WAIT") { BeamNo = beam } |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Row` · L13–15

[tests/ManualInspection/ExternalResultsHarness/Program.cs:13–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L13-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW Program.Row(int, int, int, string, string, int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| shot | int | None | True / 1 |
| cell | int | None | True / 1 |
| beam | int | None | True / 11 |
| source | string | None | True / "MEASURED" |
| judge | string | None | True / "OK" |
| minute | int | None | True / 1 |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW.ST_REVIEW_RESULT_FILE_ROW(System.DateTimeOffset, string, string, string, int, int, double, double, string) · Drilling.Common/Review/CReviewManager.cs:4236 |
| 14 | Start.AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 14 | CReviewShotNameFormatter.ToMatrixName | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Start.AddMinutes(minute) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShotNameFormatter.ToMatrixName(shot, 20) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Start.AddMinutes(minute), "R", $"CELL{cell}_SHOT{shot}", CReviewShotNameFormatter.ToMatrixName(shot, 20), 1, cell, shot / 1000.0, -.002, judge) { BeamNo = beam, DesignX = shot, DesignY = 2, ResultSource = source } |
| 15 | assignment | 값을 대상에 대입합니다: BeamNo = beam |
| 15 | assignment | 값을 대상에 대입합니다: DesignX = shot |
| 15 | assignment | 값을 대상에 대입합니다: DesignY = 2 |
| 15 | assignment | 값을 대상에 대입합니다: ResultSource = source |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `File` · L16–18

[tests/ManualInspection/ExternalResultsHarness/Program.cs:16–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L16-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA Program.File(string, params Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| path | string | None | False /  |
| rows | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new | resolved | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA.ST_REVIEW_RESULT_FILE_DATA(string, string, string, System.DateTimeOffset, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>) · Drilling.Common/Review/CReviewManager.cs:4249 |
| 17 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 17 | rows.Max | resolved | System.DateTimeOffset System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW>.Max<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, System.DateTimeOffset>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_ROW, System.DateTimeOffset>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(path) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: rows.Max(r => r.SavedAt) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(path, Path.GetFileName(path), "R", rows.Max(r => r.SavedAt), rows) { GlassId = "GLASS-1", ShiftOffsetX = 1, ShiftOffsetY = 2, IsStageSimulation = false, IsVisionSimulation = false, BeamNo = 11 } |
| 18 | assignment | 값을 대상에 대입합니다: GlassId = "GLASS-1" |
| 18 | assignment | 값을 대상에 대입합니다: ShiftOffsetX = 1 |
| 18 | assignment | 값을 대상에 대입합니다: ShiftOffsetY = 2 |
| 18 | assignment | 값을 대상에 대입합니다: IsStageSimulation = false |
| 18 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = false |
| 18 | assignment | 값을 대상에 대입합니다: BeamNo = 11 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Merge` · L19–20

[tests/ManualInspection/ExternalResultsHarness/Program.cs:19–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L19-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Program.Merge(params Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| files | Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 20 | files.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA>.Select<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>(System.Func<Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>) |
| 20 | new ST_MANUAL_EXTERNAL_RESULT | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 20 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame, files.Select(f => new ST_MANUAL_EXTERNAL_RESULT(f, "TEST")), [Target(), Target(2), Target(1, 2), Target(1, 1, 1)]) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Select(f => new ST_MANUAL_EXTERNAL_RESULT(f, "TEST")) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_EXTERNAL_RESULT(f, "TEST") |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(1, 2) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target(1, 1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `True` · L21–21

[tests/ManualInspection/ExternalResultsHarness/Program.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.True(bool) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Assertion failed") |
| 21 | if | 조건에 따라 분기합니다: if (!value) |
| 21 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Assertion failed"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["True"]
 N0["L21 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Check` · L22–26

[tests/ManualInspection/ExternalResultsHarness/Program.cs:22–26](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L22-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Check(string, System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| action | System.Action | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 24 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 24 | Results.Add | unresolved | None |
| 24 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 25 | Results.Add | unresolved | None |
| 25 | error.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 25 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new { name, passed = true }) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("PASS " + name) |
| 24 | try | 예외 처리 범위입니다: try |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Results.Add(new { name, passed = false, error = error.ToString() }) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: error.ToString() |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine("FAIL " + name + ": " + error.Message) |
| 25 | catch | 지정 예외를 처리합니다: catch (Exception error) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Check"]
 N0["L24 try"]
 M -->|포함| N0
 N1["L25 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Main` · L27–76

[tests/ManualInspection/ExternalResultsHarness/Program.cs:27–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L27-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Main(string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 29 | Check | candidate | OverloadResolutionFailure |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Check | candidate | OverloadResolutionFailure |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Check | candidate | OverloadResolutionFailure |
| 31 | True | candidate | OverloadResolutionFailure |
| 31 | Merge(File("old.csv", Row()), File("new.csv", Row(minute: 3) with { ErrorX = .004 })).Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 31 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 31 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Check | candidate | OverloadResolutionFailure |
| 32 | True | candidate | OverloadResolutionFailure |
| 32 | Merge(File("old.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 3))).Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 32 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Check | candidate | OverloadResolutionFailure |
| 33 | True | candidate | OverloadResolutionFailure |
| 33 | Merge(File("old.csv", Row()), File("new.csv", Row(source: "UNMEASURED", judge: "UNMEASURED", minute: 3))).Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 33 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Check | candidate | OverloadResolutionFailure |
| 34 | True | candidate | OverloadResolutionFailure |
| 34 | Merge(File("old.csv", Row()), File("retained.csv", Row(source: "RETAINED", minute: 3))).Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 34 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Check | candidate | OverloadResolutionFailure |
| 35 | True | candidate | OverloadResolutionFailure |
| 35 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Check | candidate | OverloadResolutionFailure |
| 36 | True | candidate | OverloadResolutionFailure |
| 36 | Merge(File("edited.csv", Row(source: "EDITED"))).Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 36 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Check | candidate | OverloadResolutionFailure |
| 37 | True | candidate | OverloadResolutionFailure |
| 37 | Merge(File("manual.csv", Row(source: "MANUAL"))).Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 37 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Check | candidate | OverloadResolutionFailure |
| 38 | True | candidate | OverloadResolutionFailure |
| 38 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Check | candidate | OverloadResolutionFailure |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Check | candidate | OverloadResolutionFailure |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Check | candidate | OverloadResolutionFailure |
| 41 | True | candidate | OverloadResolutionFailure |
| 41 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 41 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 41 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Check | candidate | OverloadResolutionFailure |
| 42 | True | candidate | OverloadResolutionFailure |
| 42 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 42 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 42 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Check | candidate | OverloadResolutionFailure |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Check | candidate | OverloadResolutionFailure |
| 44 | True | candidate | OverloadResolutionFailure |
| 44 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 44 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Check | candidate | OverloadResolutionFailure |
| 45 | True | candidate | OverloadResolutionFailure |
| 45 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Check | candidate | OverloadResolutionFailure |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Check | candidate | OverloadResolutionFailure |
| 47 | True | candidate | OverloadResolutionFailure |
| 47 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Check | candidate | OverloadResolutionFailure |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 48 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Check | candidate | OverloadResolutionFailure |
| 49 | True | candidate | OverloadResolutionFailure |
| 49 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Check | candidate | OverloadResolutionFailure |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Check | candidate | OverloadResolutionFailure |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Check | candidate | OverloadResolutionFailure |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | CManualInspectionResultProjection.Merge | resolved | Drilling.Common.Review.ST_MANUAL_RESULT_PROJECTION Drilling.Common.Review.CManualInspectionResultProjection.Merge(Drilling.Common.Review.ST_MANUAL_RESULT_FRAME, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT>, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>) · Drilling.Common/Review/CManualInspectionResultProjection.cs:43 |
| 53 | new | resolved | Drilling.Common.Review.ST_MANUAL_EXTERNAL_RESULT.ST_MANUAL_EXTERNAL_RESULT(Drilling.Common.Review.ST_REVIEW_RESULT_FILE_DATA, string) · Drilling.Common/Review/CManualInspectionResultProjection.cs:20 |
| 53 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Target | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Check | candidate | OverloadResolutionFailure |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Check | candidate | OverloadResolutionFailure |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Check | candidate | OverloadResolutionFailure |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Check | candidate | OverloadResolutionFailure |
| 57 | True | candidate | OverloadResolutionFailure |
| 57 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Check | candidate | OverloadResolutionFailure |
| 58 | True | candidate | OverloadResolutionFailure |
| 58 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Check | candidate | OverloadResolutionFailure |
| 59 | True | candidate | OverloadResolutionFailure |
| 59 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Check | candidate | OverloadResolutionFailure |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Check | candidate | OverloadResolutionFailure |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | Merge(File("f.csv", Row(beam: 0))).Rows.Keys.Single().EndsWith | resolved | bool string.EndsWith(string) |
| 61 | Merge(File("f.csv", Row(beam: 0))).Rows.Keys.Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 61 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Check | candidate | OverloadResolutionFailure |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Check | candidate | OverloadResolutionFailure |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | Merge(File("z.csv", Row()), File("a.csv", Row())).Rows.Values.Single | resolved | Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>.Single<Drilling.Common.Review.ST_MANUAL_IMPORTED_OBSERVATION>() |
| 63 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Check | candidate | OverloadResolutionFailure |
| 64 | True | candidate | OverloadResolutionFailure |
| 64 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Check | candidate | OverloadResolutionFailure |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | Merge | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | File | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Row | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | RunHardeningChecks | candidate | OverloadResolutionFailure |
| 67 | Check | candidate | OverloadResolutionFailure |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | VendorAssemblies | candidate | OverloadResolutionFailure |
| 69 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 69 | Path.GetDirectoryName | resolved | string? System.IO.Path.GetDirectoryName(string?) |
| 69 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 71 | System.IO.File.WriteAllText | resolved | void System.IO.File.WriteAllText(string, string?) |
| 71 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, string? commonAssembly, string commonAssemblySha256, string[] loadedVendorAssemblies, string scope>>(<anonymous type: string schemaVersion, bool passed,  count, Program.Failed failed, Program.Results tests, string? commonAssembly, string commonAssemblySha256, string[] loadedVendorAssemblies, string scope>, System.Text.Json.JsonSerializerOptions?) |
| 72 | assembly.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |
| 72 | Convert.ToHexString(SHA256.HashData(System.IO.File.ReadAllBytes(assembly.Location))).ToLowerInvariant | resolved | string string.ToLowerInvariant() |
| 72 | Convert.ToHexString | resolved | string System.Convert.ToHexString(byte[]) |
| 72 | SHA256.HashData | resolved | byte[] System.Security.Cryptography.SHA256.HashData(byte[]) |
| 72 | System.IO.File.ReadAllBytes | resolved | byte[] System.IO.File.ReadAllBytes(string) |
| 72 | VendorAssemblies | candidate | OverloadResolutionFailure |
| 73 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 74 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_current_frame_accepted", () => True(Merge(File("rough.csv", Row())).Rows.Count == 1)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("rough.csv", Row())).Rows.Count == 1) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("rough.csv", Row())) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("rough.csv", Row()) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("different_menus_merge_distinct_coordinates", () => True(Merge(File("rough.csv", Row()), File("fine.csv", Row(2)), File("auto.csv", Row(cell: 2))).Rows.Count == 3)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("rough.csv", Row()), File("fine.csv", Row(2)), File("auto.csv", Row(cell: 2))).Rows.Count == 3) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("rough.csv", Row()), File("fine.csv", Row(2)), File("auto.csv", Row(cell: 2))) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("rough.csv", Row()) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("fine.csv", Row(2)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("auto.csv", Row(cell: 2)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(cell: 2) |
| 31 | assignment | 값을 대상에 대입합니다: ErrorX = .004 |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("latest_actual_observation_wins", () => True(Merge(File("old.csv", Row()), File("new.csv", Row(minute: 3) with { ErrorX = .004 })).Rows.Values.Single().Row.ErrorX == .004)) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("old.csv", Row()), File("new.csv", Row(minute: 3) with { ErrorX = .004 })).Rows.Values.Single().Row.ErrorX == .004) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("new.csv", Row(minute: 3) with { ErrorX = .004 })).Rows.Values.Single() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("new.csv", Row(minute: 3) with { ErrorX = .004 })) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("old.csv", Row()) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("new.csv", Row(minute: 3) with { ErrorX = .004 }) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: 3) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("latest_error_is_visible_not_old_ok", () => True(Merge(File("old.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 3))).Rows.Values.Single().Row.Judge == "ERROR")) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("old.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 3))).Rows.Values.Single().Row.Judge == "ERROR") |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 3))).Rows.Values.Single() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 3))) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("old.csv", Row()) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("failed.csv", Row(source: "ERROR", judge: "ERROR", minute: 3)) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "ERROR", judge: "ERROR", minute: 3) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unmeasured_does_not_erase_actual_measurement", () => True(Merge(File("old.csv", Row()), File("new.csv", Row(source: "UNMEASURED", judge: "UNMEASURED", minute: 3))).Rows.Values.Single().FilePath == "old.csv")) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("old.csv", Row()), File("new.csv", Row(source: "UNMEASURED", judge: "UNMEASURED", minute: 3))).Rows.Values.Single().FilePath == "old.csv") |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("new.csv", Row(source: "UNMEASURED", judge: "UNMEASURED", minute: 3))).Rows.Values.Single() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("new.csv", Row(source: "UNMEASURED", judge: "UNMEASURED", minute: 3))) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("old.csv", Row()) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("new.csv", Row(source: "UNMEASURED", judge: "UNMEASURED", minute: 3)) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "UNMEASURED", judge: "UNMEASURED", minute: 3) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retained_new_save_time_cannot_overwrite_actual", () => True(Merge(File("old.csv", Row()), File("retained.csv", Row(source: "RETAINED", minute: 3))).Rows.Values.Single().FilePath == "old.csv")) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("old.csv", Row()), File("retained.csv", Row(source: "RETAINED", minute: 3))).Rows.Values.Single().FilePath == "old.csv") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("retained.csv", Row(source: "RETAINED", minute: 3))).Rows.Values.Single() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old.csv", Row()), File("retained.csv", Row(source: "RETAINED", minute: 3))) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("old.csv", Row()) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("retained.csv", Row(source: "RETAINED", minute: 3)) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "RETAINED", minute: 3) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retained_has_no_current_run_fallback", () => True(Merge(File("retained.csv", Row(source: "RETAINED"))).Rows.Count == 0)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("retained.csv", Row(source: "RETAINED"))).Rows.Count == 0) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("retained.csv", Row(source: "RETAINED"))) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("retained.csv", Row(source: "RETAINED")) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "RETAINED") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_edit_visible_without_measurement_promotion", () => True(Merge(File("edited.csv", Row(source: "EDITED"))).Rows.Values.Single().Row.ResultSource == "EDITED")) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("edited.csv", Row(source: "EDITED"))).Rows.Values.Single().Row.ResultSource == "EDITED") |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("edited.csv", Row(source: "EDITED"))).Rows.Values.Single() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("edited.csv", Row(source: "EDITED"))) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("edited.csv", Row(source: "EDITED")) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "EDITED") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("manual_copy_result_source_preserved", () => True(Merge(File("manual.csv", Row(source: "MANUAL"))).Rows.Values.Single().Row.ResultSource == "MANUAL")) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("manual.csv", Row(source: "MANUAL"))).Rows.Values.Single().Row.ResultSource == "MANUAL") |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("manual.csv", Row(source: "MANUAL"))).Rows.Values.Single() |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("manual.csv", Row(source: "MANUAL"))) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("manual.csv", Row(source: "MANUAL")) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "MANUAL") |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unknown_source_is_not_auto_linked", () => True(Merge(File("unknown.csv", Row(source: ""))).Rows.Count == 0)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("unknown.csv", Row(source: ""))).Rows.Count == 0) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("unknown.csv", Row(source: ""))) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("unknown.csv", Row(source: "")) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "") |
| 39 | assignment | 값을 대상에 대입합니다: RecipeId = "OTHER" |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("different_recipe_excluded", () => True(Merge(File("f.csv", Row()) with { RecipeId = "OTHER" }).RejectedFileCount == 1)) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { RecipeId = "OTHER" }).RejectedFileCount == 1) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { RecipeId = "OTHER" }) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 40 | assignment | 값을 대상에 대입합니다: GlassId = "GLASS-2" |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("different_glass_excluded", () => True(Merge(File("f.csv", Row()) with { GlassId = "GLASS-2" }).Rows.Count == 0)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { GlassId = "GLASS-2" }).Rows.Count == 0) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { GlassId = "GLASS-2" }) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 41 | assignment | 값을 대상에 대입합니다: GlassId = "UNLINKED" |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unlinked_current_glass_disables_auto_merge", () => True(CManualInspectionResultProjection.Merge(Frame with { GlassId = "UNLINKED" }, [new(File("f.csv", Row()), "TEST")], [Target()]).Rows.Count == 0)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionResultProjection.Merge(Frame with { GlassId = "UNLINKED" }, [new(File("f.csv", Row()), "TEST")], [Target()]).Rows.Count == 0) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame with { GlassId = "UNLINKED" }, [new(File("f.csv", Row()), "TEST")], [Target()]) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("f.csv", Row()), "TEST") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 42 | assignment | 값을 대상에 대입합니다: EarliestSavedAt = null |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("unknown_run_start_disables_auto_merge", () => True(CManualInspectionResultProjection.Merge(Frame with { EarliestSavedAt = null }, [new(File("f.csv", Row()), "TEST")], [Target()]).Rows.Count == 0)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionResultProjection.Merge(Frame with { EarliestSavedAt = null }, [new(File("f.csv", Row()), "TEST")], [Target()]).Rows.Count == 0) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame with { EarliestSavedAt = null }, [new(File("f.csv", Row()), "TEST")], [Target()]) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("f.csv", Row()), "TEST") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("previous_machining_run_excluded", () => True(Merge(File("old-run.csv", Row(minute: -1))).Rows.Count == 0)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("old-run.csv", Row(minute: -1))).Rows.Count == 0) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("old-run.csv", Row(minute: -1))) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("old-run.csv", Row(minute: -1)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: -1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("previous_row_cannot_hide_in_newer_file", () => True(Merge(File("mixed.csv", Row(minute: -1), Row(2, minute: 3))).Rows.Count == 1)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("mixed.csv", Row(minute: -1), Row(2, minute: 3))).Rows.Count == 1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("mixed.csv", Row(minute: -1), Row(2, minute: 3))) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("mixed.csv", Row(minute: -1), Row(2, minute: 3)) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(minute: -1) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(2, minute: 3) |
| 45 | assignment | 값을 대상에 대입합니다: RecipeId = "OTHER" |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("row_recipe_mismatch_excluded", () => True(Merge(File("f.csv", Row() with { RecipeId = "OTHER" })).RejectedRowCount == 1)) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row() with { RecipeId = "OTHER" })).RejectedRowCount == 1) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row() with { RecipeId = "OTHER" })) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row() with { RecipeId = "OTHER" }) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 46 | assignment | 값을 대상에 대입합니다: ShiftOffsetX = 1.001 |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("shift_x_mismatch_excluded", () => True(Merge(File("f.csv", Row()) with { ShiftOffsetX = 1.001 }).Rows.Count == 0)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { ShiftOffsetX = 1.001 }).Rows.Count == 0) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { ShiftOffsetX = 1.001 }) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 47 | assignment | 값을 대상에 대입합니다: ShiftOffsetY = -2 |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("shift_y_mismatch_excluded", () => True(Merge(File("f.csv", Row()) with { ShiftOffsetY = -2 }).Rows.Count == 0)) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { ShiftOffsetY = -2 }).Rows.Count == 0) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { ShiftOffsetY = -2 }) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 48 | assignment | 값을 대상에 대입합니다: ShiftOffsetX = double.NaN |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("nonfinite_shift_excluded", () => True(Merge(File("f.csv", Row()) with { ShiftOffsetX = double.NaN }).Rows.Count == 0)) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { ShiftOffsetX = double.NaN }).Rows.Count == 0) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { ShiftOffsetX = double.NaN }) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 49 | assignment | 값을 대상에 대입합니다: IsStageSimulation = true |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("simulation_real_mismatch_excluded", () => True(Merge(File("f.csv", Row()) with { IsStageSimulation = true }).Rows.Count == 0)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { IsStageSimulation = true }).Rows.Count == 0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { IsStageSimulation = true }) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 50 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = true |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("vision_mode_mismatch_excluded", () => True(Merge(File("f.csv", Row()) with { IsVisionSimulation = true }).Rows.Count == 0)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { IsVisionSimulation = true }).Rows.Count == 0) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { IsVisionSimulation = true }) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 51 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = null |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("legacy_unknown_mode_is_explicit_view_only", () => True(Merge(File("f.csv", Row()) with { IsVisionSimulation = null }).Rows.Count == 0)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { IsVisionSimulation = null }).Rows.Count == 0) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { IsVisionSimulation = null }) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 52 | assignment | 값을 대상에 대입합니다: IsSimulation = true |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("matching_explicit_simulation_mode_is_viewable", () => True(CManualInspectionResultProjection.Merge(Frame with { IsSimulation = true }, [new(File("sim.csv", Row()) with { IsStageSimulation = true, IsVisionSimulatio… |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(CManualInspectionResultProjection.Merge(Frame with { IsSimulation = true }, [new(File("sim.csv", Row()) with { IsStageSimulation = true, IsVisionSimulation = true }, "SIM")], [Target()]).Rows.Count == 1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionResultProjection.Merge(Frame with { IsSimulation = true }, [new(File("sim.csv", Row()) with { IsStageSimulation = true, IsVisionSimulation = true }, "SIM")], [Target()]) |
| 53 | assignment | 값을 대상에 대입합니다: IsStageSimulation = true |
| 53 | assignment | 값을 대상에 대입합니다: IsVisionSimulation = true |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(File("sim.csv", Row()) with { IsStageSimulation = true, IsVisionSimulation = true }, "SIM") |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("sim.csv", Row()) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Target() |
| 54 | assignment | 값을 대상에 대입합니다: DesignX = null |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("missing_geometry_is_explicit_view_only", () => True(Merge(File("f.csv", Row() with { DesignX = null })).Rows.Count == 0)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row() with { DesignX = null })).Rows.Count == 0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row() with { DesignX = null })) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row() with { DesignX = null }) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 55 | assignment | 값을 대상에 대입합니다: HeadNo = 2 |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("changed_head_geometry_excluded", () => True(Merge(File("f.csv", Row() with { HeadNo = 2 })).Rows.Count == 0)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row() with { HeadNo = 2 })).Rows.Count == 0) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row() with { HeadNo = 2 })) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row() with { HeadNo = 2 }) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 56 | assignment | 값을 대상에 대입합니다: DesignY = 2.001 |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("changed_design_geometry_excluded", () => True(Merge(File("f.csv", Row() with { DesignY = 2.001 })).Rows.Count == 0)) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row() with { DesignY = 2.001 })).Rows.Count == 0) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row() with { DesignY = 2.001 })) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row() with { DesignY = 2.001 }) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 57 | assignment | 값을 대상에 대입합니다: DesignX = 1.0000009 |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("geometry_tolerance_boundary_allowed", () => True(Merge(File("f.csv", Row() with { DesignX = 1.0000009 })).Rows.Count == 1)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row() with { DesignX = 1.0000009 })).Rows.Count == 1) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row() with { DesignX = 1.0000009 })) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row() with { DesignX = 1.0000009 }) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 58 | assignment | 값을 대상에 대입합니다: ErrorX = double.PositiveInfinity |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("nonfinite_measurement_excluded", () => True(Merge(File("f.csv", Row() with { ErrorX = double.PositiveInfinity })).Rows.Count == 0)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row() with { ErrorX = double.PositiveInfinity })).Rows.Count == 0) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row() with { ErrorX = double.PositiveInfinity })) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row() with { ErrorX = double.PositiveInfinity }) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 59 | assignment | 값을 대상에 대입합니다: ErrorX = double.NaN |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("error_has_no_invented_numeric_requirement", () => True(Merge(File("f.csv", Row(source: "ERROR", judge: "ERROR") with { ErrorX = double.NaN })).Rows.Count == 1)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row(source: "ERROR", judge: "ERROR") with { ErrorX = double.NaN })).Rows.Count == 1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row(source: "ERROR", judge: "ERROR") with { ErrorX = double.NaN })) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row(source: "ERROR", judge: "ERROR") with { ErrorX = double.NaN }) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(source: "ERROR", judge: "ERROR") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("per_beam_identity_is_distinct", () => True(Merge(File("f.csv", Row(), Row(beam: 1))).Rows.Count == 2)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row(), Row(beam: 1))).Rows.Count == 2) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row(), Row(beam: 1))) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row(), Row(beam: 1)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(beam: 1) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("missing_row_beam_uses_file_beam", () => True(Merge(File("f.csv", Row(beam: 0))).Rows.Keys.Single().EndsWith("B11"))) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row(beam: 0))).Rows.Keys.Single().EndsWith("B11")) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row(beam: 0))).Rows.Keys.Single().EndsWith("B11") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row(beam: 0))).Rows.Keys.Single() |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row(beam: 0))) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row(beam: 0)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(beam: 0) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("duplicate_rows_reject_whole_file", () => True(Merge(File("f.csv", Row(), Row())).RejectedFileCount == 1)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row(), Row())).RejectedFileCount == 1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row(), Row())) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row(), Row()) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("tie_break_is_deterministic", () => True(Merge(File("z.csv", Row()), File("a.csv", Row())).Rows.Values.Single().FilePath == "a.csv")) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("z.csv", Row()), File("a.csv", Row())).Rows.Values.Single().FilePath == "a.csv") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("z.csv", Row()), File("a.csv", Row())).Rows.Values.Single() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("z.csv", Row()), File("a.csv", Row())) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("z.csv", Row()) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("a.csv", Row()) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("nonexistent_coordinate_not_invented", () => True(Merge(File("f.csv", Row(19))).Rows.Count == 0)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row(19))).Rows.Count == 0) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row(19))) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row(19)) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row(19) |
| 65 | assignment | 값을 대상에 대입합니다: SavedAt = Start |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("future_row_cannot_override_file_timestamp", () => True(Merge(File("f.csv", Row()) with { SavedAt = Start }).Rows.Count == 0)) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(Merge(File("f.csv", Row()) with { SavedAt = Start }).Rows.Count == 0) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Merge(File("f.csv", Row()) with { SavedAt = Start }) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File("f.csv", Row()) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Row() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunHardeningChecks() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("vendor_assemblies_not_loaded", () => True(VendorAssemblies().Length == 0)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(VendorAssemblies().Length == 0) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VendorAssemblies() |
| 68 | conditional-expression | 조건에 따라 결과식을 선택합니다: args.Length == 2 && args[0] == "--report" ? args[1] : "external-results.json" |
| 68 | local-declaration | 지역 변수를 선언합니다: var output = args.Length == 2 && args[0] == "--report" ? args[1] : "external-results.json"; |
| 68 | variable-initializer | 변수의 초기값을 지정합니다: output = args.Length == 2 && args[0] == "--report" ? args[1] : "external-results.json" |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(Path.GetDirectoryName(Path.GetFullPath(output))!) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetDirectoryName(Path.GetFullPath(output)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(output) |
| 70 | local-declaration | 지역 변수를 선언합니다: var assembly = typeof(CManualInspectionResultProjection).Assembly; |
| 70 | variable-initializer | 변수의 초기값을 지정합니다: assembly = typeof(CManualInspectionResultProjection).Assembly |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.WriteAllText(output, JsonSerializer.Serialize(new { schemaVersion = "a3-manual-external-results/1", passed = Failed == 0, count = Results.Count, failed = Failed, tests = Results, commonAssembly = assembly.… |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { schemaVersion = "a3-manual-external-results/1", passed = Failed == 0, count = Results.Count, failed = Failed, tests = Results, commonAssembly = assembly.GetName().Name, commonAssemblySha256… |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: assembly.GetName() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(System.IO.File.ReadAllBytes(assembly.Location))).ToLowerInvariant() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToHexString(SHA256.HashData(System.IO.File.ReadAllBytes(assembly.Location))) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SHA256.HashData(System.IO.File.ReadAllBytes(assembly.Location)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.IO.File.ReadAllBytes(assembly.Location) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VendorAssemblies() |
| 73 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine($"External result projection: {Results.Count - Failed}/{Results.Count} passed. {output}") |
| 75 | conditional-expression | 조건에 따라 결과식을 선택합니다: Failed == 0 ? 0 : 1 |
| 75 | return | 호출자에게 값 또는 제어를 반환합니다: return Failed == 0 ? 0 : 1; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `VendorAssemblies` · L77–78

[tests/ManualInspection/ExternalResultsHarness/Program.cs:77–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ExternalResultsHarness/Program.cs#L77-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Program.VendorAssemblies() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string[] |
| 소속 타입 | source:tests/ManualInspection/ExternalResultsHarness/Program.cs:95:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | AppDomain.CurrentDomain.GetAssemblies().Select(a => a.GetName().Name ?? "") .Where(name => new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib", "NpEthernet", "NpSerial", "UsbDllWrap" }.Any(vendor => name.Contains(vendor, StringComparison.OrdinalIgnoreCase))).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 77 | AppDomain.CurrentDomain.GetAssemblies().Select(a => a.GetName().Name ?? "") .Where | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Where<string>(System.Func<string, bool>) |
| 77 | AppDomain.CurrentDomain.GetAssemblies().Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Reflection.Assembly>.Select<System.Reflection.Assembly, string>(System.Func<System.Reflection.Assembly, string>) |
| 77 | AppDomain.CurrentDomain.GetAssemblies | resolved | System.Reflection.Assembly[] System.AppDomain.GetAssemblies() |
| 77 | a.GetName | resolved · 동적 구현 선택 가능 | System.Reflection.AssemblyName System.Reflection.Assembly.GetName() |
| 78 | new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib", "NpEthernet", "NpSerial", "UsbDllWrap" }.Any | resolved | bool System.Collections.Generic.IEnumerable<string>.Any<string>(System.Func<string, bool>) |
| 78 | name.Contains | resolved | bool string.Contains(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies().Select(a => a.GetName().Name ?? "") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.GetName() |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies().Select(a => a.GetName().Name ?? "") .Where(name => new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib", "NpEthernet", "NpSerial", "UsbDllWrap" }.A… |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: AppDomain.CurrentDomain.GetAssemblies().Select(a => a.GetName().Name ?? "") .Where(name => new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib", "NpEthernet", "NpSerial", "UsbDllWrap" }.A… |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { "Aerotech", "Automation1", "ACS.SPii", "Newport.XPS", "CmdLib", "DeviceIOLib", "NpEthernet", "NpSerial", "UsbDllWrap" }.Any(vendor => name.Contains(vendor, StringComparison.OrdinalIgnoreCase)) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.Contains(vendor, StringComparison.OrdinalIgnoreCase) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/ExternalResultsHarness/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
