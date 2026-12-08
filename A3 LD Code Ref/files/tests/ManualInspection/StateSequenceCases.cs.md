# tests/ManualInspection/StateSequenceCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9 |
| 원본 SHA256 | 02f5e6fb13bd5360a062b003e579f900f83017f569a0c2c21b495b75ee25dd73 |
| 파일 분류 | code |
| 원본 크기/행 | 9,529 bytes / 137 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/StateSequenceCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/5b263b6a00cb09dfa610.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–137 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunStateSequenceChecks | MethodDeclaration | L7–125 | void Program.RunStateSequenceChecks() |
| NextError | MethodDeclaration | L127–127 | double Program.NextError(System.Random) |
| OffsetState | MethodDeclaration | L128–129 | string Program.OffsetState(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace) |
| RoundTripState | MethodDeclaration | L130–136 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Program.RoundTripState(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunStateSequenceChecks` · L7–125

[tests/ManualInspection/StateSequenceCases.cs:7–125](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/StateSequenceCases.cs#L7-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunStateSequenceChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/StateSequenceCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | Check | candidate | OverloadResolutionFailure |
| 13 | new Random | resolved | System.Random.Random(int) |
| 14 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 14 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 15 | new List<KeyValuePair<string, string>> | resolved | System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.List() |
| 21 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 21 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 22 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 23 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 25 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 26 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | w.UndoReferenceCopy | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.UndoReferenceCopy() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:855 |
| 29 | True | candidate | OverloadResolutionFailure |
| 29 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 29 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 33 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 34 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 35 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 35 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 37 | True | candidate | OverloadResolutionFailure |
| 38 | RoundTripState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 39 | True | candidate | OverloadResolutionFailure |
| 39 | w.Operation!.RemainingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 39 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 40 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 41 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 41 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 45 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 45 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 46 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 47 | random.Next | resolved · 동적 구현 선택 가능 | int System.Random.Next(int) |
| 49 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | reserved.ConsumedMeasurements.ContainsKey | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, string>.ContainsKey(string) |
| 51 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | w.AbortApply | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortApply(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1217 |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | reserved.ConsumedMeasurements.Where | resolved | System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>.Where<System.Collections.Generic.KeyValuePair<string, string>>(System.Func<System.Collections.Generic.KeyValuePair<string, string>, bool>) |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | True | candidate | OverloadResolutionFailure |
| 55 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 56 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 56 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | True | candidate | OverloadResolutionFailure |
| 56 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 58 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 59 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 60 | consumed.AddRange | resolved | void System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.AddRange(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 61 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | True | candidate | OverloadResolutionFailure |
| 62 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 63 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | True | candidate | OverloadResolutionFailure |
| 63 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 65 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 65 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | True | candidate | OverloadResolutionFailure |
| 65 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 66 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 67 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 68 | consumed.AddRange | resolved | void System.Collections.Generic.List<System.Collections.Generic.KeyValuePair<string, string>>.AddRange(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) |
| 69 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 70 | random.Next | resolved · 동적 구현 선택 가능 | int System.Random.Next(int) |
| 72 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | w.AbortRestore | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.AbortRestore(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1298 |
| 73 | True | candidate | OverloadResolutionFailure |
| 73 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 74 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 76 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 78 | RoundTripState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | True | candidate | OverloadResolutionFailure |
| 79 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 80 | Throws | candidate | OverloadResolutionFailure |
| 80 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 80 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | True | candidate | OverloadResolutionFailure |
| 80 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 80 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 86 | new DateTimeOffset(2030, 1, 1, 0, 0, 0, TimeSpan.Zero).AddMinutes | resolved | System.DateTimeOffset System.DateTimeOffset.AddMinutes(double) |
| 86 | new DateTimeOffset | resolved | System.DateTimeOffset.DateTimeOffset(int, int, int, int, int, int, System.TimeSpan) |
| 87 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 87 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | NextError | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | True | candidate | OverloadResolutionFailure |
| 93 | w.MergeImportedObservations | resolved | int Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MergeImportedObservations(System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, System.DateTimeOffset>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:180 |
| 93 | new Dictionary<string, DateTimeOffset> | resolved | System.Collections.Generic.Dictionary<string, System.DateTimeOffset>.Dictionary() |
| 93 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | True | candidate | OverloadResolutionFailure |
| 94 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 94 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Throws | candidate | OverloadResolutionFailure |
| 95 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 95 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 96 | True | candidate | OverloadResolutionFailure |
| 96 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 97 | True | candidate | OverloadResolutionFailure |
| 97 | w.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 98 | True | candidate | OverloadResolutionFailure |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | True | candidate | OverloadResolutionFailure |
| 99 | w.ActiveOffsets.Values.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.All<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, bool>) |
| 100 | True | candidate | OverloadResolutionFailure |
| 105 | Check | candidate | OverloadResolutionFailure |
| 107 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 108 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 109 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | True | candidate | OverloadResolutionFailure |
| 110 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 110 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 111 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 111 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | RoundTripState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 113 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | True | candidate | OverloadResolutionFailure |
| 114 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 114 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 114 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | w.PreviewReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewReferenceCopy(string, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:769 |
| 115 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | w.ConfirmReferenceCopy | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ConfirmReferenceCopy(Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW, System.Collections.Generic.IEnumerable<string>, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:806 |
| 116 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | True | candidate | OverloadResolutionFailure |
| 117 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 117 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 117 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | True | candidate | OverloadResolutionFailure |
| 118 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 119 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 119 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |
| 120 | RoundTripState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 121 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 122 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 122 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | True | candidate | OverloadResolutionFailure |
| 123 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 123 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 123 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 123 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 123 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("seeded_state_sequences_preserve_shared_shot_values_and_consumed_raw_32x6", () => { for (var seed = 0; seed < 32; seed++) { var random = new Random(0x3A001 + seed); var w = Workspace([Point(1), Point(1, beam: 1), P… |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: seed = 0 |
| 11 | for | 초기화·조건·증감이 있는 반복입니다: for (var seed = 0; seed < 32; seed++) |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Random(0x3A001 + seed) |
| 13 | local-declaration | 지역 변수를 선언합니다: var random = new Random(0x3A001 + seed); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: random = new Random(0x3A001 + seed) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1), Point(1, beam: 1), Point(2), Point(3)]) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, beam: 1) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 14 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1), Point(1, beam: 1), Point(2), Point(3)]); |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1), Point(1, beam: 1), Point(2), Point(3)]) |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<KeyValuePair<string, string>>() |
| 15 | local-declaration | 지역 변수를 선언합니다: var consumed = new List<KeyValuePair<string, string>>(); |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: consumed = new List<KeyValuePair<string, string>>() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: cycle = 0 |
| 16 | for | 초기화·조건·증감이 있는 반복입니다: for (var cycle = 0; cycle < 6; cycle++) |
| 18 | local-declaration | 지역 변수를 선언합니다: var prefix = $"S{seed}/C{cycle}"; |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: prefix = $"S{seed}/C{cycle}" |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 21 | if | 조건에 따라 분기합니다: if (!w.GetPoint(Key(2)).IsDirectMeasurement) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2),Measurement(NextError(random),-NextError(random),raw:prefix+"/COPY-REFERENCE")) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(NextError(random),-NextError(random),raw:prefix+"/COPY-REFERENCE") |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 23 | local-declaration | 지역 변수를 선언합니다: var previousTarget = w.GetPoint(Key(3)); |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: previousTarget = w.GetPoint(Key(3)) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 24 | local-declaration | 지역 변수를 선언합니다: var beforeCopy = OffsetState(w); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: beforeCopy = OffsetState(w) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(2), [Key(3)]) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 25 | local-declaration | 지역 변수를 선언합니다: var copy = w.PreviewReferenceCopy(Key(2), [Key(3)]); |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: copy = w.PreviewReferenceCopy(Key(2), [Key(3)]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(copy, [Key(3)], prefix + " temporary representative") |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(3)).ProxySource is not null) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.UndoReferenceCopy() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(3)) == previousTarget && OffsetState(w) == beforeCopy) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 33 | local-declaration | 지역 변수를 선언합니다: var operation = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: operation = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect, [Key(1), Key(2)])) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(NextError(random), -NextError(random), raw: prefix + "/RAW1"), operation.Id) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(NextError(random), -NextError(random), raw: prefix + "/RAW1") |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(operation.Id, Key(1)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(operation.Id, EN_MANUAL_OPERATION_STATE.Stopped) |
| 36 | local-declaration | 지역 변수를 선언합니다: var stopped = w.CompleteOperation(operation.Id, EN_MANUAL_OPERATION_STATE.Stopped); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: stopped = w.CompleteOperation(operation.Id, EN_MANUAL_OPERATION_STATE.Stopped) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!stopped.AutoCorrectionAllowed && w.HasIncompleteMeasurements) |
| 38 | assignment | 값을 대상에 대입합니다: w = RoundTripState(w) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundTripState(w) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.HasIncompleteMeasurements && w.Operation!.RemainingKeys.SequenceEqual([Key(2)])) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Operation!.RemainingKeys.SequenceEqual([Key(2)]) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, w.Operation!.RemainingKeys, isRetry: true)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, w.Operation!.RemainingKeys, isRetry: true) |
| 40 | local-declaration | 지역 변수를 선언합니다: var retry = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, w.Operation!.RemainingKeys, isRetry: true)); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: retry = w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure, w.Operation!.RemainingKeys, isRetry: true)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2), Measurement(-NextError(random), NextError(random), raw: prefix + "/RAW2"), retry.Id) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(-NextError(random), NextError(random), raw: prefix + "/RAW2") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(retry.Id, Key(2)) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.CompleteOperation(retry.Id).AutoCorrectionAllowed && !w.HasIncompleteMeasurements) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(retry.Id) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: random.Next(2) |
| 47 | if | 조건에 따라 분기합니다: if (random.Next(2) == 0) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 49 | local-declaration | 지역 변수를 선언합니다: var beforeAbort = OffsetState(w); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: beforeAbort = OffsetState(w) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 50 | local-declaration | 지역 변수를 선언합니다: var reserved = w.CreateApplySnapshot(false); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: reserved = w.CreateApplySnapshot(false) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.IsBusy && reserved.ConsumedMeasurements.ContainsKey(Key(1, beam: 1))) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reserved.ConsumedMeasurements.ContainsKey(Key(1, beam: 1)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1, beam: 1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortApply(reserved) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.IsBusy && OffsetState(w) == beforeAbort) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: reserved.ConsumedMeasurements.Where(pair => pair.Key == Key(1)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 54 | foreach | 컬렉션 요소를 순회합니다: foreach (var token in reserved.ConsumedMeasurements.Where(pair => pair.Key == Key(1))) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.WasConsumed(token.Key, token.Value)) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(token.Key, token.Value) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 58 | local-declaration | 지역 변수를 선언합니다: var first = w.CreateApplySnapshot(false); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: first = w.CreateApplySnapshot(false) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(first, prefix + "/APPLY1", "synthetic state-sequence writer") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: consumed.AddRange(first.ConsumedMeasurements) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 61 | local-declaration | 지역 변수를 선언합니다: var expectedRestored = OffsetState(w); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: expectedRestored = OffsetState(w) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets[Key(1)] == w.ActiveOffsets[Key(1, beam: 1)]) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1, beam: 1) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 66 | local-declaration | 지역 변수를 선언합니다: var second = w.CreateApplySnapshot(false); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: second = w.CreateApplySnapshot(false) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(second, prefix + "/APPLY2", "synthetic state-sequence writer") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: consumed.AddRange(second.ConsumedMeasurements) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 69 | local-declaration | 지역 변수를 선언합니다: var restore = w.CreateRestorePreviousSnapshot(); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: restore = w.CreateRestorePreviousSnapshot() |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: random.Next(2) |
| 70 | if | 조건에 따라 분기합니다: if (random.Next(2) == 0) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.AbortRestore(restore) |
| 72 | local-declaration | 지역 변수를 선언합니다: var beforeAbort = OffsetState(w); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: beforeAbort = OffsetState(w) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(OffsetState(w) == beforeAbort && !w.IsBusy) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 74 | assignment | 값을 대상에 대입합니다: restore = w.CreateRestorePreviousSnapshot() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(restore, prefix + "/RESTORE", "synthetic rollback after independent Shot apply") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(OffsetState(w) == expectedRestored) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 78 | assignment | 값을 대상에 대입합니다: w = RoundTripState(w) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundTripState(w) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.WasConsumed(token.Key, token.Value)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(token.Key, token.Value) |
| 79 | foreach | 컬렉션 요소를 순회합니다: foreach (var token in consumed) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BuildDirectCandidate([Key(2)])) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.GetPoint(Key(2)).HasFiniteError) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 84 | local-declaration | 지역 변수를 선언합니다: var beforeImport = OffsetState(w); |
| 84 | variable-initializer | 변수의 초기값을 지정합니다: beforeImport = OffsetState(w) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 85 | local-declaration | 지역 변수를 선언합니다: var beforeHistory = w.CaptureSession().History.Count; |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: beforeHistory = w.CaptureSession().History.Count |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DateTimeOffset(2030, 1, 1, 0, 0, 0, TimeSpan.Zero).AddMinutes(cycle + seed * 10) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DateTimeOffset(2030, 1, 1, 0, 0, 0, TimeSpan.Zero) |
| 86 | local-declaration | 지역 변수를 선언합니다: var observed = new DateTimeOffset(2030, 1, 1, 0, 0, 0, TimeSpan.Zero).AddMinutes(cycle + seed * 10); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: observed = new DateTimeOffset(2030, 1, 1, 0, 0, 0, TimeSpan.Zero).AddMinutes(cycle + seed * 10) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 87 | local-declaration | 지역 변수를 선언합니다: var imported = w.GetPoint(Key(3)) with { Source = "IMPORTED", Judge = cycle % 2 == 0 ? "OK" : "NG", ErrorXUm = NextError(random), ErrorYUm = -NextError(random), OriginalMeasurement = null, ProxySource = null }; |
| 87 | variable-initializer | 변수의 초기값을 지정합니다: imported = w.GetPoint(Key(3)) with { Source = "IMPORTED", Judge = cycle % 2 == 0 ? "OK" : "NG", ErrorXUm = NextError(random), ErrorYUm = -NextError(random), OriginalMeasurement = null, ProxySource = null } |
| 89 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 89 | assignment | 값을 대상에 대입합니다: Judge = cycle % 2 == 0 ? "OK" : "NG" |
| 89 | conditional-expression | 조건에 따라 결과식을 선택합니다: cycle % 2 == 0 ? "OK" : "NG" |
| 90 | assignment | 값을 대상에 대입합니다: ErrorXUm = NextError(random) |
| 90 | assignment | 값을 대상에 대입합니다: ErrorYUm = -NextError(random) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextError(random) |
| 91 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = null |
| 91 | assignment | 값을 대상에 대입합니다: ProxySource = null |
| 93 | assignment | 값을 대상에 대입합니다: [Key(3)] = observed |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.MergeImportedObservations([imported], new Dictionary<string, DateTimeOffset> { [Key(3)] = observed }) == 1) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MergeImportedObservations([imported], new Dictionary<string, DateTimeOffset> { [Key(3)] = observed }) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, DateTimeOffset> { [Key(3)] = observed } |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(OffsetState(w) == beforeImport && !w.GetPoint(Key(3)).IsDirectMeasurement) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(3)) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(() => w.BuildDirectCandidate([Key(3)])) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(3)]) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.CaptureSession().History.Count > beforeHistory) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.WasConsumed(token.Key, token.Value)) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.WasConsumed(token.Key, token.Value) |
| 97 | foreach | 컬렉션 요소를 순회합니다: foreach (var token in consumed) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets[Key(1)] == w.ActiveOffsets[Key(1, beam: 1)]) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1, beam: 1) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets.Values.All(value => value.IsFinite)) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.Values.All(value => value.IsFinite) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Revisions[i].ParentId == w.Revisions[i - 1].Id) |
| 100 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 1; i < w.Revisions.Count; i++) |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: i = 1 |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("ng_proxy_session_remeasure_reference_preserves_copy_snapshot_until_explicit_recopy", () => { var w = Workspace([Point(1, 4, -3, "NG"), Point(2, judge: "ERROR"), Point(3)]); var preview = w.PreviewReferenceCopy(Key… |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1, 4, -3, "NG"), Point(2, judge: "ERROR"), Point(3)]) |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1, 4, -3, "NG") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2, judge: "ERROR") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 107 | local-declaration | 지역 변수를 선언합니다: var w = Workspace([Point(1, 4, -3, "NG"), Point(2, judge: "ERROR"), Point(3)]); |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: w = Workspace([Point(1, 4, -3, "NG"), Point(2, judge: "ERROR"), Point(3)]) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 108 | local-declaration | 지역 변수를 선언합니다: var preview = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 108 | variable-initializer | 변수의 초기값을 지정합니다: preview = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(preview, [Key(2)], "synthetic NG representative") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).Judge == "NG" && !w.ValidateCandidate(true).Ok) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 111 | local-declaration | 지역 변수를 선언합니다: var oldProxy = w.GetPoint(Key(2)).ProxySource; |
| 111 | variable-initializer | 변수의 초기값을 지정합니다: oldProxy = w.GetPoint(Key(2)).ProxySource |
| 112 | assignment | 값을 대상에 대입합니다: w = RoundTripState(w) |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundTripState(w) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1), Measurement(2, -1, raw: "NEW_OK_REFERENCE")) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2, -1, raw: "NEW_OK_REFERENCE") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).ProxySource == oldProxy && w.GetPoint(Key(2)).Judge == "NG") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 115 | local-declaration | 지역 변수를 선언합니다: var freshCopy = w.PreviewReferenceCopy(Key(1), [Key(2)]); |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: freshCopy = w.PreviewReferenceCopy(Key(1), [Key(2)]) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ConfirmReferenceCopy(freshCopy, [Key(2)], "explicit current representative") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).Judge == "OK" && w.GetPoint(Key(2)).ProxySource!.ReferenceMeasurementToken != oldProxy!.ReferenceMeasurementToken) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(true).Ok) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(true) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(true) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot, "NG_COPY_THEN_OK", "synthetic proxy writer") |
| 119 | local-declaration | 지역 변수를 선언합니다: var snapshot = w.CreateApplySnapshot(true); |
| 119 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = w.CreateApplySnapshot(true) |
| 120 | assignment | 값을 대상에 대입합니다: w = RoundTripState(w) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RoundTripState(w) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(restore, "NG_COPY_ROLLBACK", "synthetic proxy rollback") |
| 121 | local-declaration | 지역 변수를 선언합니다: var restore = w.CreateRestorePreviousSnapshot(); |
| 121 | variable-initializer | 변수의 초기값을 지정합니다: restore = w.CreateRestorePreviousSnapshot() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(2)], 0, 0) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).Judge == "UNMEASURED" && w.GetPoint(Key(2)).ProxySource is null && w.GetPoint(Key(2)).OriginalMeasurement is not null) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunStateSequenceChecks"]
 N0["L11 for"]
 M -->|포함| N0
 N1["L16 for"]
 N0 -->|포함| N1
 N2["L21 if"]
 N1 -->|포함| N2
 N3["L47 if"]
 N1 -->|포함| N3
 N4["L54 foreach"]
 N3 -->|포함| N4
 N5["L70 if"]
 N1 -->|포함| N5
 N6["L79 foreach"]
 N1 -->|포함| N6
 N7["L97 foreach"]
 N1 -->|포함| N7
 N8["L100 for"]
 N1 -->|포함| N8
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NextError` · L127–127

[tests/ManualInspection/StateSequenceCases.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/StateSequenceCases.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Program.NextError(System.Random) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | double |
| 소속 타입 | source:tests/ManualInspection/StateSequenceCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| random | System.Random | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 127 | random.Next | resolved · 동적 구현 선택 가능 | int System.Random.Next(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: random.Next(10, 1500) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `OffsetState` · L128–129

[tests/ManualInspection/StateSequenceCases.cs:128–129](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/StateSequenceCases.cs#L128-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.OffsetState(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/StateSequenceCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 128 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 128 | w.ActiveOffsets.OrderBy(pair => pair.Key) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.Select<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>) |
| 128 | w.ActiveOffsets.OrderBy | resolved | System.Linq.IOrderedEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>> System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.OrderBy<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.OrderBy(pair => pair.Key) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("&#124;", w.ActiveOffsets.OrderBy(pair => pair.Key) .Select(pair => $"{pair.Key}:{pair.Value.XUm:R},{pair.Value.YUm:R}")) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.OrderBy(pair => pair.Key) .Select(pair => $"{pair.Key}:{pair.Value.XUm:R},{pair.Value.YUm:R}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RoundTripState` · L130–136

[tests/ManualInspection/StateSequenceCases.cs:130–136](https://github.com/kjuws10-rgb/A3Drilling/blob/c8fadf0b395fc32771f0c8a3aaabb8d9d972baf9/tests/ManualInspection/StateSequenceCases.cs#L130-L136)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace Program.RoundTripState(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace |
| 소속 타입 | source:tests/ManualInspection/StateSequenceCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 132 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 133 | fresh.RestoreSessionJson | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSessionJson(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1472 |
| 133 | w.ExportSessionJson | resolved | string Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ExportSessionJson(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1465 |
| 134 | True | candidate | OverloadResolutionFailure |
| 134 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | OffsetState | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 132 | local-declaration | 지역 변수를 선언합니다: var fresh = new CManualInspectionWorkspace(); |
| 132 | variable-initializer | 변수의 초기값을 지정합니다: fresh = new CManualInspectionWorkspace() |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fresh.RestoreSessionJson(w.ExportSessionJson(), w.Context!, w.Points, w.ActiveOffsets, InsideField) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ExportSessionJson() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(OffsetState(fresh) == OffsetState(w) && !fresh.IsBusy) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(fresh) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetState(w) |
| 135 | return | 호출자에게 값 또는 제어를 반환합니다: return fresh; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/StateSequenceCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
