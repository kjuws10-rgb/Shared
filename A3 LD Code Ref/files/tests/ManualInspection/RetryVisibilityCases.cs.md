# tests/ManualInspection/RetryVisibilityCases.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 18163da9e979912858298d6f38509fbd7d5d92540619e18d841a400ed0dfb216 |
| 파일 분류 | code |
| 원본 크기/행 | 8,415 bytes / 93 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/RetryVisibilityCases.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/6492e0da8df83440734c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| Program | ClassDeclaration | 4–93 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RunRetryVisibilityChecks | MethodDeclaration | L6–92 | void Program.RunRetryVisibilityChecks() |
| Interrupted | LocalFunctionStatement | L8–13 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Interrupted(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, bool) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `RunRetryVisibilityChecks` · L6–92

[tests/ManualInspection/RetryVisibilityCases.cs:6–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/RetryVisibilityCases.cs#L6-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.RunRetryVisibilityChecks() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/RetryVisibilityCases.cs:75:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | Check | candidate | OverloadResolutionFailure |
| 16 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 16 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 16 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 17 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 17 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | True | candidate | OverloadResolutionFailure |
| 18 | preview.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 18 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 18 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 19 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 19 | True | candidate | OverloadResolutionFailure |
| 19 | retry.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 19 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 21 | Check | candidate | OverloadResolutionFailure |
| 23 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 23 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 23 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 23 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 24 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 24 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 24 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 25 | JsonSerializer.Deserialize<ST_MANUAL_OPERATION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION? System.Text.Json.JsonSerializer.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION>(string, System.Text.Json.JsonSerializerOptions?) |
| 25 | w.Audit.Single | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Single<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |
| 26 | True | candidate | OverloadResolutionFailure |
| 26 | archived.CompletedKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 26 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 26 | archived.RemainingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 26 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | True | candidate | OverloadResolutionFailure |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 27 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 27 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 28 | True | candidate | OverloadResolutionFailure |
| 28 | w.ActiveOffsets.All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>.All<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Func<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, bool>) |
| 29 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 29 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 29 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 29 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 30 | True | candidate | OverloadResolutionFailure |
| 30 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 30 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 30 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 30 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 30 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 30 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 32 | Check | candidate | OverloadResolutionFailure |
| 36 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 36 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 36 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 36 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 37 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 37 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 38 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 38 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 39 | True | candidate | OverloadResolutionFailure |
| 40 | True | candidate | OverloadResolutionFailure |
| 40 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 40 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 40 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 40 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 40 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 43 | Check | candidate | OverloadResolutionFailure |
| 45 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 45 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 45 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | Throws | candidate | OverloadResolutionFailure |
| 46 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 46 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | True | candidate | OverloadResolutionFailure |
| 47 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 48 | Throws | candidate | OverloadResolutionFailure |
| 48 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 48 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | Throws | candidate | OverloadResolutionFailure |
| 49 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 50 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 50 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | w.SetLimits | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SetLimits(Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:218 |
| 51 | Throws | candidate | OverloadResolutionFailure |
| 51 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 51 | True | candidate | OverloadResolutionFailure |
| 51 | w.Audit.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |
| 52 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Point | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Throws | candidate | OverloadResolutionFailure |
| 53 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 53 | True | candidate | OverloadResolutionFailure |
| 53 | w.Audit.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |
| 55 | Check | candidate | OverloadResolutionFailure |
| 57 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 57 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 57 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Throws | candidate | OverloadResolutionFailure |
| 58 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 58 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 58 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Throws | candidate | OverloadResolutionFailure |
| 59 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 59 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | Throws | candidate | OverloadResolutionFailure |
| 59 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 60 | True | candidate | OverloadResolutionFailure |
| 60 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | w.Operation.RemainingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 60 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Check | candidate | OverloadResolutionFailure |
| 64 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 64 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 65 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 65 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 66 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 66 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 66 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 67 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 67 | True | candidate | OverloadResolutionFailure |
| 67 | w.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 67 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | w.PreviewBulkCorrection().Keys.Contains | resolved | bool System.Collections.Generic.IEnumerable<string>.Contains<string>(string) |
| 68 | w.PreviewBulkCorrection | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewBulkCorrection(System.Collections.Generic.IEnumerable<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:361 |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | w.BuildDirectCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BuildDirectCandidate(System.Collections.Generic.IEnumerable<string>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:456 |
| 68 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | True | candidate | OverloadResolutionFailure |
| 68 | w.ValidateCandidate | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_VALIDATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.ValidateCandidate(bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:954 |
| 70 | Check | candidate | OverloadResolutionFailure |
| 72 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 72 | w.SeedConsumedMeasurements | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.SeedConsumedMeasurements(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, string>>) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1450 |
| 72 | new | resolved | System.Collections.Generic.KeyValuePair<string, string>.KeyValuePair(string, string) |
| 72 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 73 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 73 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 74 | new CManualInspectionWorkspace | resolved | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CManualInspectionWorkspace() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:16 |
| 74 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 75 | True | candidate | OverloadResolutionFailure |
| 75 | restored.Operation.RemainingKeys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 75 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | True | candidate | OverloadResolutionFailure |
| 76 | restored.Audit.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |
| 76 | JsonSerializer.Deserialize<ST_MANUAL_OPERATION> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION? System.Text.Json.JsonSerializer.Deserialize<Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION>(string, System.Text.Json.JsonSerializerOptions?) |
| 77 | True | candidate | OverloadResolutionFailure |
| 77 | restored.WasConsumed | resolved | bool Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.WasConsumed(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1442 |
| 77 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 77 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | restored.GetPoint | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.GetPoint(string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:147 |
| 77 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 79 | Check | candidate | OverloadResolutionFailure |
| 81 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 81 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 82 | True | candidate | OverloadResolutionFailure |
| 82 | w.Audit.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |
| 82 | retry.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 82 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 83 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 83 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | True | candidate | OverloadResolutionFailure |
| 84 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |
| 86 | Check | candidate | OverloadResolutionFailure |
| 88 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Interrupted | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | w.CaptureSession | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CaptureSession() · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1425 |
| 88 | new Dictionary<string,long> | resolved | System.Collections.Generic.Dictionary<string, long>.Dictionary() |
| 89 | Workspace | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | Throws | candidate | OverloadResolutionFailure |
| 89 | restored.RestoreSession | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RestoreSession(Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION, Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator?, System.Collections.Generic.IReadOnlySet<string>?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1483 |
| 90 | True | candidate | OverloadResolutionFailure |
| 90 | restored.Audit.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>.Any<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_AUDIT, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_new_selection_preview_is_non_mutating_and_original_retry_stays_optional",()=> { var w=Workspace();var prior=Interrupted(w);var audit=w.Audit.Count;var point=w.GetPoint(Key(2)); var preview=w.PreviewOperation… |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 16 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 16 | local-declaration | 지역 변수를 선언합니다: var prior=Interrupted(w); |
| 16 | local-declaration | 지역 변수를 선언합니다: var audit=w.Audit.Count; |
| 16 | local-declaration | 지역 변수를 선언합니다: var point=w.GetPoint(Key(2)); |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: prior=Interrupted(w) |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: audit=w.Audit.Count |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: point=w.GetPoint(Key(2)) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 17 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]); |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!preview.IsRetry&&preview.Keys.SequenceEqual([Key(3)])&&w.Operation==prior&&w.HasIncompleteMeasurements&&w.Audit.Count==audit&&w.GetPoint(Key(2))==point) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: preview.Keys.SequenceEqual([Key(3)]) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prior.RemainingKeys,true) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(retry.Keys.SequenceEqual([Key(2)])) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: retry.Keys.SequenceEqual([Key(2)]) |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 19 | local-declaration | 지역 변수를 선언합니다: var retry=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prior.RemainingKeys,true); |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: retry=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prior.RemainingKeys,true) |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_new_begin_archives_original_queue_and_invalidates_only_unreceived_old_residual",()=> { var w=Workspace();var original=w.GetPoint(Key(2)).OriginalMeasurement;var prior=Interrupted(w);var completed=w.GetPoint(… |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 23 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 23 | local-declaration | 지역 변수를 선언합니다: var original=w.GetPoint(Key(2)).OriginalMeasurement; |
| 23 | local-declaration | 지역 변수를 선언합니다: var prior=Interrupted(w); |
| 23 | local-declaration | 지역 변수를 선언합니다: var completed=w.GetPoint(Key(1)); |
| 23 | local-declaration | 지역 변수를 선언합니다: var active=w.ActiveOffsets; |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: original=w.GetPoint(Key(2)).OriginalMeasurement |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: prior=Interrupted(w) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: completed=w.GetPoint(Key(1)) |
| 23 | variable-initializer | 변수의 초기값을 지정합니다: active=w.ActiveOffsets |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 24 | local-declaration | 지역 변수를 선언합니다: var next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])); |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(w.Audit.Single(a=>a.Kind=="OP_SUPERSEDED").Message) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Audit.Single(a=>a.Kind=="OP_SUPERSEDED") |
| 25 | local-declaration | 지역 변수를 선언합니다: var archived=JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(w.Audit.Single(a=>a.Kind=="OP_SUPERSEDED").Message)!; |
| 25 | variable-initializer | 변수의 초기값을 지정합니다: archived=JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(w.Audit.Single(a=>a.Kind=="OP_SUPERSEDED").Message)! |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(archived.Id==prior.Id&&archived.CompletedKeys.SequenceEqual([Key(1)])&&archived.RemainingKeys.SequenceEqual([Key(2)])&&next.Id!=prior.Id) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: archived.CompletedKeys.SequenceEqual([Key(1)]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: archived.RemainingKeys.SequenceEqual([Key(2)]) |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(1))==completed&&w.GetPoint(Key(2)).OriginalMeasurement==original&&w.GetPoint(Key(2)).Judge=="UNMEASURED"&&w.GetPoint(Key(2)).ErrorXUm is null) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(1)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.ActiveOffsets.All(pair=>pair.Value==active[pair.Key])) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ActiveOffsets.All(pair=>pair.Value==active[pair.Key]) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(3),Measurement(2,3,raw:"NEW-SELECTION"),next.Id) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,3,raw:"NEW-SELECTION") |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(next.Id,Key(3)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(next.Id) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.HasIncompleteMeasurements&&!w.PreviewBulkCorrection().Keys.Contains(Key(2))&&w.PreviewBulkCorrection().Keys.Contains(Key(1))) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(Key(2)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(Key(1)) |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 30 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_manual_move_measure_and_flying_can_replace_idle_failed_queue_without_auto_correction",()=> { foreach(var kind in new[]{EN_MANUAL_OPERATION_KIND.Move,EN_MANUAL_OPERATION_KIND.Measure,EN_MANUAL_OPERATION_KIND.… |
| 34 | foreach | 컬렉션 요소를 순회합니다: foreach (var kind in new[]{EN_MANUAL_OPERATION_KIND.Move,EN_MANUAL_OPERATION_KIND.Measure,EN_MANUAL_OPERATION_KIND.MoveMeasure,EN_MANUAL_OPERATION_KIND.Flying}) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(kind,[Key(3)])) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(kind,[Key(3)]) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 36 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 36 | local-declaration | 지역 변수를 선언합니다: var operation=w.BeginOperation(w.PreviewOperation(kind,[Key(3)])); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: operation=w.BeginOperation(w.PreviewOperation(kind,[Key(3)])) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(3),Measurement(2,1,raw:"MANUAL-NEW"),operation.Id) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(2,1,raw:"MANUAL-NEW") |
| 37 | if | 조건에 따라 분기합니다: if (kind!=EN_MANUAL_OPERATION_KIND.Move) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(operation.Id,Key(3)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(operation.Id) |
| 38 | local-declaration | 지역 변수를 선언합니다: var result=w.CompleteOperation(operation.Id); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: result=w.CompleteOperation(operation.Id) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!result.AutoCorrectionAllowed&&!w.HasIncompleteMeasurements&&w.Context!.RevisionId==Initial.RevisionId) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2)).Judge=="UNMEASURED"&&!w.PreviewBulkCorrection().Keys.Contains(Key(2))) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(Key(2)) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_running_stale_masked_and_legacy_auto_requests_cannot_replace_original_queue",()=> { var w=Workspace();var running=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)])); Throws((… |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)])) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)]) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 45 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 45 | local-declaration | 지역 변수를 선언합니다: var running=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)])); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: running=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1)])) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Operation!.Id==running.Id) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(running.Id,EN_MANUAL_OPERATION_STATE.Stopped) |
| 47 | local-declaration | 지역 변수를 선언합니다: var prior=w.Operation; |
| 47 | local-declaration | 지역 변수를 선언합니다: var count=w.Audit.Count; |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: prior=w.Operation |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: count=w.Audit.Count |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect,[Key(3)])) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MeasureAndCorrect,[Key(3)]) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,["UNKNOWN"])) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,["UNKNOWN"]) |
| 50 | assignment | 값을 대상에 대입합니다: MaxTotalUm=201 |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SetLimits(DefaultLimits with { MaxTotalUm=201 }) |
| 50 | local-declaration | 지역 변수를 선언합니다: var preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: preview=w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.BeginOperation(preview)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(preview) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Operation==prior&&!w.Audit.Any(a=>a.Kind=="OP_SUPERSEDED")) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Audit.Any(a=>a.Kind=="OP_SUPERSEDED") |
| 52 | assignment | 값을 대상에 대입합니다: Masked=true |
| 52 | assignment | 값을 대상에 대입합니다: w=Workspace([Point(1),Point(2),masked]) |
| 52 | assignment | 값을 대상에 대입합니다: prior=Interrupted(w) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(3) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace([Point(1),Point(2),masked]) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(1) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Point(2) |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 52 | local-declaration | 지역 변수를 선언합니다: var masked=Point(3) with { Masked=true }; |
| 52 | variable-initializer | 변수의 초기값을 지정합니다: masked=Point(3) with { Masked=true } |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[masked.Key])) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[masked.Key]) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Operation==prior&&!w.Audit.Any(a=>a.Kind=="OP_SUPERSEDED")) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Audit.Any(a=>a.Kind=="OP_SUPERSEDED") |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_previous_operation_late_measurement_and_completion_cannot_change_new_operation",()=> { var w=Workspace();var prior=Interrupted(w);var next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMea… |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 57 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 57 | local-declaration | 지역 변수를 선언합니다: var prior=Interrupted(w); |
| 57 | local-declaration | 지역 변수를 선언합니다: var next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])); |
| 57 | local-declaration | 지역 변수를 선언합니다: var before=w.GetPoint(Key(2)); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: prior=Interrupted(w) |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])) |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: before=w.GetPoint(Key(2)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.RecordMeasurement(Key(2),Measurement(9,9,raw:"LATE"),prior.Id)) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2),Measurement(9,9,raw:"LATE"),prior.Id) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(9,9,raw:"LATE") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.MarkOperationPointCompleted(prior.Id,Key(2))) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(prior.Id,Key(2)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>w.CompleteOperation(prior.Id)) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(prior.Id) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.Operation!.Id==next.Id&&w.GetPoint(Key(2))==before&&w.Operation.RemainingKeys.SequenceEqual([Key(3)])) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Operation.RemainingKeys.SequenceEqual([Key(3)]) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_new_response_ng_is_preserved_even_if_completion_was_interrupted",()=> { var w=Workspace();var prior=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)])); w.RecordMeasure… |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)])) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)]) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 64 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 64 | local-declaration | 지역 변수를 선언합니다: var prior=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)])); |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: prior=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)])) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2),Measurement(8,5,"NG","CURRENT-NG"),prior.Id) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(8,5,"NG","CURRENT-NG") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(prior.Id,EN_MANUAL_OPERATION_STATE.Error,"stop after response") |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)])) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)]) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 66 | local-declaration | 지역 변수를 선언합니다: var ng=w.GetPoint(Key(2)); |
| 66 | local-declaration | 지역 변수를 선언합니다: var next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)])); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: ng=w.GetPoint(Key(2)) |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.Move,[Key(3)])) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(next.Id,Key(3)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(next.Id) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(w.GetPoint(Key(2))==ng&&ng.Judge=="NG") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.GetPoint(Key(2)) |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.PreviewBulkCorrection().Keys.Contains(Key(2))) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection().Keys.Contains(Key(2)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewBulkCorrection() |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BuildDirectCandidate([Key(2)]) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.ValidateCandidate(false).Ok) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.ValidateCandidate(false) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_session_preserves_superseded_queue_audit_current_remaining_raw_and_ledger",()=> { var w=Workspace();var prior=Interrupted(w);w.SeedConsumedMeasurements([new(Key(1),"DURABLE-CONSUMED")]); var next=w.BeginOper… |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.SeedConsumedMeasurements([new(Key(1),"DURABLE-CONSUMED")]) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Key(1),"DURABLE-CONSUMED") |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 72 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 72 | local-declaration | 지역 변수를 선언합니다: var prior=Interrupted(w); |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: prior=Interrupted(w) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)]) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 73 | local-declaration | 지역 변수를 선언합니다: var next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])); |
| 73 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: next=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(3)])) |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionWorkspace() |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(saved,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 74 | local-declaration | 지역 변수를 선언합니다: var restored=new CManualInspectionWorkspace(); |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: restored=new CManualInspectionWorkspace() |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Operation!.Id==next.Id&&restored.Operation.State==EN_MANUAL_OPERATION_STATE.Stopped&&restored.Operation.RemainingKeys.SequenceEqual([Key(3)])) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Operation.RemainingKeys.SequenceEqual([Key(3)]) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(3) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Audit.Any(a=>a.Kind=="OP_SUPERSEDED"&&JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(a.Message)!.Id==prior.Id)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Audit.Any(a=>a.Kind=="OP_SUPERSEDED"&&JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(a.Message)!.Id==prior.Id) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Deserialize<ST_MANUAL_OPERATION>(a.Message) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.WasConsumed(Key(1),"DURABLE-CONSUMED")&&restored.GetPoint(Key(2)).OriginalMeasurement is not null&&restored.GetPoint(Key(2)).Judge=="UNMEASURED") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.WasConsumed(Key(1),"DURABLE-CONSUMED") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.GetPoint(Key(2)) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_explicit_original_remaining_never_supersedes_or_reenables_auto_apply",()=> { var w=Workspace();var prior=Interrupted(w);var retry=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prio… |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prior.RemainingKeys,true)) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prior.RemainingKeys,true) |
| 81 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 81 | local-declaration | 지역 변수를 선언합니다: var prior=Interrupted(w); |
| 81 | local-declaration | 지역 변수를 선언합니다: var retry=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prior.RemainingKeys,true)); |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: prior=Interrupted(w) |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: retry=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,prior.RemainingKeys,true)) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.Audit.Any(a=>a.Kind=="OP_SUPERSEDED")&&retry.Keys.SequenceEqual([Key(2)])) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.Audit.Any(a=>a.Kind=="OP_SUPERSEDED") |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: retry.Keys.SequenceEqual([Key(2)]) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(2),Measurement(1,2,raw:"RETRY-VALID"),retry.Id) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(1,2,raw:"RETRY-VALID") |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(retry.Id,Key(2)) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(!w.CompleteOperation(retry.Id).AutoCorrectionAllowed&&!w.HasIncompleteMeasurements) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(retry.Id) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Check("retry_session_missing_before_versions_is_rejected_instead_of_partly_superseding",()=> { var w=Workspace();Interrupted(w);var saved=w.CaptureSession();saved=saved with { Operation=saved.Operation! with { Measuremen… |
| 88 | assignment | 값을 대상에 대입합니다: saved=saved with { Operation=saved.Operation! with { MeasurementVersionsBefore=new Dictionary<string,long>() } } |
| 88 | assignment | 값을 대상에 대입합니다: Operation=saved.Operation! with { MeasurementVersionsBefore=new Dictionary<string,long>() } |
| 88 | assignment | 값을 대상에 대입합니다: MeasurementVersionsBefore=new Dictionary<string,long>() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interrupted(w) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CaptureSession() |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string,long>() |
| 88 | local-declaration | 지역 변수를 선언합니다: var w=Workspace(); |
| 88 | local-declaration | 지역 변수를 선언합니다: var saved=w.CaptureSession(); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: w=Workspace() |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: saved=w.CaptureSession() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Workspace() |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Throws(()=>restored.RestoreSession(saved,Initial,w.Points,w.ActiveOffsets,InsideField)) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.RestoreSession(saved,Initial,w.Points,w.ActiveOffsets,InsideField) |
| 89 | local-declaration | 지역 변수를 선언합니다: var restored=Workspace(); |
| 89 | variable-initializer | 변수의 초기값을 지정합니다: restored=Workspace() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: True(restored.Operation is null&&!restored.Audit.Any(a=>a.Kind=="OP_SUPERSEDED")) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: restored.Audit.Any(a=>a.Kind=="OP_SUPERSEDED") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunRetryVisibilityChecks"]
 N0["L34 foreach"]
 M -->|포함| N0
 N1["L37 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Interrupted` · L8–13

[tests/ManualInspection/RetryVisibilityCases.cs:8–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/RetryVisibilityCases.cs#L8-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Interrupted(Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace, bool) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION |
| 소속 타입 | source:tests/ManualInspection/RetryVisibilityCases.cs:75:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| w | Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace | None | False /  |
| partial | bool | None | True / true |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | w.BeginOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.BeginOperation(Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1332 |
| 10 | w.PreviewOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_PREVIEW Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.PreviewOperation(Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Collections.Generic.IEnumerable<string>, bool) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1313 |
| 10 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 10 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | w.RecordMeasurement | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.RecordMeasurement(string, Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT, string?) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:247 |
| 11 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | Measurement | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 11 | w.MarkOperationPointCompleted | resolved | void Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.MarkOperationPointCompleted(string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1351 |
| 11 | Key | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 12 | w.CompleteOperation | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATION_COMPLETION Drilling.Common.Review.ManualInspection.CManualInspectionWorkspace.CompleteOperation(string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE, string) · Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1369 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)])) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)]) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(2) |
| 10 | local-declaration | 지역 변수를 선언합니다: var operation=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)])); |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: operation=w.BeginOperation(w.PreviewOperation(EN_MANUAL_OPERATION_KIND.MoveMeasure,[Key(1),Key(2)])) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.RecordMeasurement(Key(1),Measurement(7,2,raw:"PARTIAL-NEW"),operation.Id) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measurement(7,2,raw:"PARTIAL-NEW") |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.MarkOperationPointCompleted(operation.Id,Key(1)) |
| 11 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Key(1) |
| 11 | if | 조건에 따라 분기합니다: if (partial) |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: w.CompleteOperation(operation.Id,EN_MANUAL_OPERATION_STATE.Error,"synthetic unfinished response") |
| 12 | return | 호출자에게 값 또는 제어를 반환합니다: return w.Operation!; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Interrupted"]
 N0["L11 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/tests/ManualInspection/RetryVisibilityCases.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
