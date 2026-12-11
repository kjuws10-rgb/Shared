# tests/ManualInspection/PerformanceSafetyCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | cf92871148194ed1397d10e0584b2935c01fb8626ee184171405eb8baaa4e72a |
| 파일 분류 | code |
| 원본 크기/행 | 5,308 bytes / 64 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/PerformanceSafetyCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/570ac0525d620bb87b7e.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 3–64 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunPerformanceSafetyChecks | MethodDeclaration | L5–63 | void Program.RunPerformanceSafetyChecks() |
| Save | LocalFunctionStatement | L47–48 | void Save(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunPerformanceSafetyChecks` · L5–63

[tests/ManualInspection/PerformanceSafetyCases.cs:5–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/PerformanceSafetyCases.cs#L5-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunPerformanceSafetyChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceSafetyCases.cs:50:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 7 | Check | candidate | OverloadResolutionFailure |
| 9 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 9 | a.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 9 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Throws | candidate | OverloadResolutionFailure |
| 10 | b.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 11 | a.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 12 | a.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 12 | True | candidate | OverloadResolutionFailure |
| 12 | started.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 12 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | a.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 14 | Check | candidate | OverloadResolutionFailure |
| 16 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 16 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | w.Load | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.Load(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:79 |
| 17 | Throws | candidate | OverloadResolutionFailure |
| 17 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)])).Keys.Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 18 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 18 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 18 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 20 | Check | candidate | OverloadResolutionFailure |
| 22 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 22 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 22 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 23 | w.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 23 | Throws | candidate | OverloadResolutionFailure |
| 23 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 25 | Check | candidate | OverloadResolutionFailure |
| 28 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 28 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 29 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 29 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | change | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace>.Invoke(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace) |
| 29 | Throws | candidate | OverloadResolutionFailure |
| 29 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 31 | Check | candidate | OverloadResolutionFailure |
| 33 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 33 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 33 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 34 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 34 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 34 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 35 | Throws | candidate | OverloadResolutionFailure |
| 35 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 36 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 36 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 36 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Throws | candidate | OverloadResolutionFailure |
| 36 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 38 | Check | candidate | OverloadResolutionFailure |
| 40 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 40 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Throws | candidate | OverloadResolutionFailure |
| 41 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | Throws | candidate | OverloadResolutionFailure |
| 41 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 41 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 42 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 42 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | True | candidate | OverloadResolutionFailure |
| 43 | points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | w.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | Check | candidate | OverloadResolutionFailure |
| 49 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 49 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | True | candidate | OverloadResolutionFailure |
| 50 | originalPoints.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 51 | w.BuildScopedOffsetReplacementCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildScopedOffsetReplacementCandidate(int, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Collections.Generic.IReadOnlySet<string>, string, bool, string, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:630 |
| 51 | w.ActiveInitializedOffsetKeys.ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>() |
| 51 | Save | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | True | candidate | OverloadResolutionFailure |
| 52 | w.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 52 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | savedPoints.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 52 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | w.CreateRestorePreviousSnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateRestorePreviousSnapshot() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1224 |
| 53 | w.CommitRestored | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitRestored(Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1261 |
| 54 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Offset | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | True | candidate | OverloadResolutionFailure |
| 54 | w.Points.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 54 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Check | candidate | OverloadResolutionFailure |
| 59 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 60 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 60 | change | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace>.Invoke(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace) |
| 61 | True | candidate | OverloadResolutionFailure |
| 61 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 61 | Throws | candidate | OverloadResolutionFailure |
| 61 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("operation_preview_is_local_to_workspace_even_for_identical_loaded_data",()=> { var a=Workspace();var b=Workspace();var preview=a.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]); Throws(()=>b.BeginO… |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 9 | local-declaration | 지역 변수를 선언합니다: var a=Workspace(); |
| 9 | local-declaration | 지역 변수를 선언합니다: var b=Workspace(); |
| 9 | local-declaration | 지역 변수를 선언합니다: var preview=a.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]); |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: a=Workspace() |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: b=Workspace() |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: preview=a.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>b.BeginOperation(preview)) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: b.BeginOperation(preview) |
| 11 | assignment | 값을 대상에 대입합니다: _=a.Points |
| 11 | assignment | 값을 대상에 대입합니다: _=a.ActiveOffsets |
| 11 | assignment | 값을 대상에 대입합니다: _=a.CaptureSession() |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.CaptureSession() |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.BeginOperation(preview) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(started.Keys.SequenceEqual([Key(1)])) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: started.Keys.SequenceEqual([Key(1)]) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.CompleteOperation(started.Id,EN_MANUAL_OPERATION_STATE.Stopped) |
| 12 | local-declaration | 지역 변수를 선언합니다: var started=a.BeginOperation(preview); |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: started=a.BeginOperation(preview) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_frame_reload_never_resurrects_an_earlier_operation_preview",()=> { var w=Workspace();var preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)]); w.Load(Initial,w.Points,w.ActiveOffsets,DefaultL… |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)]) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 16 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 16 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)]); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)]) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Load(Initial,w.Points,w.ActiveOffsets,DefaultLimits,InsideField) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BeginOperation(preview)) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(preview) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)])).Keys.Single()==Key(1)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)])).Keys.Single() |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)])) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Measure,[Key(1)]) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("same_frame_session_restore_never_resurrects_an_earlier_operation_preview",()=> { var w=Workspace();var preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]);var session=w.CaptureSession(); w.Re… |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 22 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 22 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]); |
| 22 | local-declaration | 지역 변수를 선언합니다: var session=w.CaptureSession(); |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 22 | variable-initializer | 변수의 초기값을 지정합니다: session=w.CaptureSession() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RestoreSession(session,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BeginOperation(preview)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(preview) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("measurement_and_limit_changes_reject_old_operation_previews",()=> { foreach(var change in new Action<CManualInspectionWorkspace>[] {w=>w.RecordMeasurement(Key(1),Measurement(2,1,raw:"FRESH_FOR_STAMP")),w=>w.SetLim… |
| 27 | foreach | 컬렉션 요소를 순회합니다: foreach (var change in new Action<CManualInspectionWorkspace>[] {w=>w.RecordMeasurement(Key(1),Measurement(2,1,raw:"FRESH_FOR_STAMP")),w=>w.SetLimits(DefaultLimits with{MaxDeltaUm=29})}) |
| 28 | assignment | 값을 대상에 대입합니다: MaxDeltaUm=29 |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(2,1,raw:"FRESH_FOR_STAMP")) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,1,raw:"FRESH_FOR_STAMP") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with{MaxDeltaUm=29}) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: change(w) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BeginOperation(preview)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(preview) |
| 29 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 29 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]); |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("stopped_operation_and_new_candidate_changes_reject_old_operation_previews",()=> { var w=Workspace();var old=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]); var active=w.BeginOperation(w.PreviewO… |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 33 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 33 | local-declaration | 지역 변수를 선언합니다: var old=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]); |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: old=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)])) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)]) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(active.Id,EN_MANUAL_OPERATION_STATE.Stopped) |
| 34 | local-declaration | 지역 변수를 선언합니다: var active=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)])); |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: active=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(2)])) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BeginOperation(old)) |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(old) |
| 36 | assignment | 값을 대상에 대입합니다: w=Workspace() |
| 36 | assignment | 값을 대상에 대입합니다: old=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BeginOperation(old)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(old) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("cached_point_and_offset_snapshots_are_readonly_and_previous_values_do_not_change",()=> { var w=Workspace();var points=w.Points;var values=w.ActiveOffsets;var point=points.Single(p=>p.Key==Key(1)); Throws(()=>((ILi… |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Single(p=>p.Key==Key(1)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 40 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 40 | local-declaration | 지역 변수를 선언합니다: var points=w.Points; |
| 40 | local-declaration | 지역 변수를 선언합니다: var values=w.ActiveOffsets; |
| 40 | local-declaration | 지역 변수를 선언합니다: var point=points.Single(p=>p.Key==Key(1)); |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: points=w.Points |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: values=w.ActiveOffsets |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: point=points.Single(p=>p.Key==Key(1)) |
| 41 | assignment | 값을 대상에 대입합니다: ((IList<ST_MANUAL_POINT>)points)[0]=Point(4) |
| 41 | assignment | 값을 대상에 대입합니다: ((IDictionary<string,ST_MANUAL_OFFSET>)values)[Key(1)]=new(99,99) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>((IList<ST_MANUAL_POINT>)points)[0]=Point(4)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(4) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>((IDictionary<string,ST_MANUAL_OFFSET>)values)[Key(1)]=new(99,99)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(99,99) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(7,1,raw:"NEW_CACHE_POINT")) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(7,1,raw:"NEW_CACHE_POINT") |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(points.Single(p=>p.Key==Key(1))==point&&point.ErrorXUm==3&&w.Points.Single(p=>p.Key==Key(1)).ErrorXUm==7) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Single(p=>p.Key==Key(1)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Single(p=>p.Key==Key(1)) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(values[Key(1)],0,0) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("offset_save_init_and_undo_refresh_caches_without_mutating_previous_snapshots",()=> { static void Save(CManualInspectionWorkspace w,string id) {True(w.ValidateCandidate(false).Ok);var snapshot=w.CreateApplySnapshot… |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"CACHE-SAVED") |
| 49 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 49 | local-declaration | 지역 변수를 선언합니다: var original=w.ActiveOffsets; |
| 49 | local-declaration | 지역 변수를 선언합니다: var originalPoints=w.Points; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: original=w.ActiveOffsets |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: originalPoints=w.Points |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(saved[Key(1)],3,-2) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(original[Key(1)],0,0) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!originalPoints.Single(p=>p.Key==Key(1)).HasAppliedOffsetEvidence) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originalPoints.Single(p=>p.Key==Key(1)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 50 | local-declaration | 지역 변수를 선언합니다: var saved=w.ActiveOffsets; |
| 50 | local-declaration | 지역 변수를 선언합니다: var savedPoints=w.Points; |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.ActiveOffsets |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: savedPoints=w.Points |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildScopedOffsetReplacementCandidate(1,w.ActiveOffsets,w.ActiveInitializedOffsetKeys.ToHashSet(),"current Cell Init",true) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveInitializedOffsetKeys.ToHashSet() |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(w,"CACHE-INIT") |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],0,0) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(saved[Key(1)],3,-2) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Points.Single(p=>p.Key==Key(1)).IsMeasurementOffsetInitialized&&!savedPoints.Single(p=>p.Key==Key(1)).IsMeasurementOffsetInitialized) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Single(p=>p.Key==Key(1)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: savedPoints.Single(p=>p.Key==Key(1)) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateRestorePreviousSnapshot() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitRestored(restore,"CACHE-UNDO","undo") |
| 53 | local-declaration | 지역 변수를 선언합니다: var initialized=w.ActiveOffsets; |
| 53 | local-declaration | 지역 변수를 선언합니다: var restore=w.CreateRestorePreviousSnapshot(); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: initialized=w.ActiveOffsets |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: restore=w.CreateRestorePreviousSnapshot() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(w.ActiveOffsets[Key(1)],3,-2) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Offset(initialized[Key(1)],0,0) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.Points.Single(p=>p.Key==Key(1)).IsMeasurementOffsetInitialized) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Points.Single(p=>p.Key==Key(1)) |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("persisted_candidate_source_fingerprint_still_rejects_changed_raw_and_limits",()=> { foreach(var change in new Action<CManualInspectionWorkspace>[] {w=>w.RecordMeasurement(Key(1),Measurement(2,1,raw:"CHANGED_PERSIS… |
| 58 | foreach | 컬렉션 요소를 순회합니다: foreach (var change in new Action<CManualInspectionWorkspace>[] {w=>w.RecordMeasurement(Key(1),Measurement(2,1,raw:"CHANGED_PERSISTED_PROOF")),w=>w.SetLimits(DefaultLimits with{MaxTotalUm=199})}) |
| 59 | assignment | 값을 대상에 대입합니다: MaxTotalUm=199 |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(2,1,raw:"CHANGED_PERSISTED_PROOF")) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,1,raw:"CHANGED_PERSISTED_PROOF") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with{MaxTotalUm=199}) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(1)]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: change(w) |
| 60 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 60 | local-declaration | 지역 변수를 선언합니다: var fingerprint=w.Candidate!.SourceFingerprint; |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: fingerprint=w.Candidate!.SourceFingerprint |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok&&w.Candidate!.SourceFingerprint==fingerprint) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CreateApplySnapshot(false)) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunPerformanceSafetyChecks"]
 N0["L27 foreach"]
 M -->|포함| N0
 N1["L58 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Save` · L47–48

[tests/ManualInspection/PerformanceSafetyCases.cs:47–48](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/PerformanceSafetyCases.cs#L47-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Save(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, string) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/PerformanceSafetyCases.cs:50:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| id | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 48 | True | candidate | OverloadResolutionFailure |
| 48 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 48 | w.CreateApplySnapshot | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CreateApplySnapshot(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1093 |
| 48 | w.CommitApplied | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CommitApplied(Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT, string, string, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1140 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ValidateCandidate(false).Ok) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CreateApplySnapshot(false) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CommitApplied(snapshot,id,"cache public state verification") |
| 48 | local-declaration | 지역 변수를 선언합니다: var snapshot=w.CreateApplySnapshot(false); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=w.CreateApplySnapshot(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/PerformanceSafetyCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
