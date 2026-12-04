# Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 534ec2c0cadcd95d147dcd1a63d7db897aadaf8e7f67928c7fa2b6a9c310838b |
| 파일 분류 | code |
| 원본 크기/행 | 19,202 bytes / 303 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../../diagrams/files/55b171e973b0c418b176.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| ST_MANUAL_OFFSET | RecordStructDeclaration | 6–10 | ST_MANUAL_OFFSET |
| ST_MANUAL_CONTEXT | RecordDeclaration | 13–17 | ST_MANUAL_CONTEXT |
| ST_MANUAL_LIMITS | RecordDeclaration | 20–20 | ST_MANUAL_LIMITS |
| ST_MANUAL_MEASUREMENT | RecordDeclaration | 27–35 | ST_MANUAL_MEASUREMENT |
| ST_MANUAL_PROXY | RecordDeclaration | 37–50 | ST_MANUAL_PROXY |
| ST_MANUAL_STATE_COPY | RecordDeclaration | 53–58 | ST_MANUAL_STATE_COPY |
| ST_MANUAL_OPERATOR_RESULT | RecordDeclaration | 61–71 | ST_MANUAL_OPERATOR_RESULT |
| ST_MANUAL_POINT | RecordDeclaration | 77–123 | ST_MANUAL_POINT |
| EN_MANUAL_CANDIDATE_STATE | EnumDeclaration | 125–125 | EN_MANUAL_CANDIDATE_STATE |
| EN_MANUAL_OPERATION_KIND | EnumDeclaration | 126–126 | EN_MANUAL_OPERATION_KIND |
| EN_MANUAL_OPERATION_STATE | EnumDeclaration | 127–127 | EN_MANUAL_OPERATION_STATE |
| EN_MANUAL_RESULT_OFFSET_MODE | EnumDeclaration | 128–128 | EN_MANUAL_RESULT_OFFSET_MODE |
| ST_MANUAL_CANDIDATE_ROW | RecordDeclaration | 130–133 | ST_MANUAL_CANDIDATE_ROW |
| ST_MANUAL_VALIDATION | RecordDeclaration | 135–137 | ST_MANUAL_VALIDATION |
| ST_MANUAL_CANDIDATE | RecordDeclaration | 139–160 | ST_MANUAL_CANDIDATE |
| ST_MANUAL_COPY_TARGET | RecordDeclaration | 162–163 | ST_MANUAL_COPY_TARGET |
| ST_MANUAL_COPY_PREVIEW | RecordDeclaration | 165–176 | ST_MANUAL_COPY_PREVIEW |
| ST_MANUAL_REFERENCE_VALUE | RecordDeclaration | 178–180 | ST_MANUAL_REFERENCE_VALUE |
| ST_MANUAL_STATE_COPY_PREVIEW | RecordDeclaration | 182–184 | ST_MANUAL_STATE_COPY_PREVIEW |
| ST_MANUAL_APPLY_SNAPSHOT | RecordDeclaration | 187–210 | ST_MANUAL_APPLY_SNAPSHOT |
| ST_MANUAL_RESTORE_SNAPSHOT | RecordDeclaration | 212–225 | ST_MANUAL_RESTORE_SNAPSHOT |
| ST_MANUAL_BULK_PREVIEW | RecordDeclaration | 228–233 | ST_MANUAL_BULK_PREVIEW |
| ST_MANUAL_REVISION | RecordDeclaration | 235–241 | ST_MANUAL_REVISION |
| ST_MANUAL_OPERATION_PREVIEW | RecordDeclaration | 243–245 | ST_MANUAL_OPERATION_PREVIEW |
| ST_MANUAL_OPERATION | RecordDeclaration | 247–251 | ST_MANUAL_OPERATION |
| ST_MANUAL_OPERATION_COMPLETION | RecordDeclaration | 253–254 | ST_MANUAL_OPERATION_COMPLETION |
| ST_MANUAL_FIELD_RESULT | RecordDeclaration | 257–261 | ST_MANUAL_FIELD_RESULT |
| ManualInspectionFieldEvaluator | DelegateDeclaration | 262–263 | public delegate ST_MANUAL_FIELD_RESULT ManualInspectionFieldEvaluator( ST_MANUAL_POINT point, ST_MANUAL_OFFSET finalDesignOffsetUm, ST_MANUAL_LIMITS limits); |
| ST_MANUAL_SCATTER | RecordDeclaration | 265–269 | ST_MANUAL_SCATTER |
| ST_MANUAL_AUDIT | RecordDeclaration | 271–271 | ST_MANUAL_AUDIT |
| ST_MANUAL_WORKING_STATE | RecordDeclaration | 272–276 | ST_MANUAL_WORKING_STATE |
| ST_MANUAL_HISTORY | RecordDeclaration | 277–279 | ST_MANUAL_HISTORY |
| ST_MANUAL_CONSUMED_MEASUREMENT | RecordDeclaration | 280–280 | ST_MANUAL_CONSUMED_MEASUREMENT |
| ST_MANUAL_SESSION | RecordDeclaration | 283–303 | ST_MANUAL_SESSION |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Zero | PropertyDeclaration | L8–8 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.Zero |
| IsFinite | PropertyDeclaration | L9–9 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.IsFinite |
| LineageValid | PropertyDeclaration | L15–15 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.LineageValid |
| get_LineageValid | GetAccessorDeclaration | L15–15 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.LineageValid.get |
| set_LineageValid | InitAccessorDeclaration | L15–15 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.LineageValid.init |
| SourceResultPath | PropertyDeclaration | L16–16 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.SourceResultPath |
| get_SourceResultPath | GetAccessorDeclaration | L16–16 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.SourceResultPath.get |
| set_SourceResultPath | InitAccessorDeclaration | L16–16 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.SourceResultPath.init |
| ScannerErrorXUm | PropertyDeclaration | L31–31 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorXUm |
| get_ScannerErrorXUm | GetAccessorDeclaration | L31–31 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorXUm.get |
| set_ScannerErrorXUm | InitAccessorDeclaration | L31–31 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorXUm.init |
| ScannerErrorYUm | PropertyDeclaration | L32–32 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorYUm |
| get_ScannerErrorYUm | GetAccessorDeclaration | L32–32 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorYUm.get |
| set_ScannerErrorYUm | InitAccessorDeclaration | L32–32 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorYUm.init |
| RawData | PropertyDeclaration | L33–33 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.RawData |
| get_RawData | GetAccessorDeclaration | L33–33 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.RawData.get |
| set_RawData | InitAccessorDeclaration | L33–33 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.RawData.init |
| MeasuredAt | PropertyDeclaration | L34–34 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.MeasuredAt |
| get_MeasuredAt | GetAccessorDeclaration | L34–34 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.MeasuredAt.get |
| set_MeasuredAt | InitAccessorDeclaration | L34–34 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.MeasuredAt.init |
| CoordinateSignature | PropertyDeclaration | L41–41 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CoordinateSignature |
| get_CoordinateSignature | GetAccessorDeclaration | L41–41 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CoordinateSignature.get |
| set_CoordinateSignature | InitAccessorDeclaration | L41–41 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CoordinateSignature.init |
| ReferenceMeasurementToken | PropertyDeclaration | L42–42 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceMeasurementToken |
| get_ReferenceMeasurementToken | GetAccessorDeclaration | L42–42 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceMeasurementToken.get |
| set_ReferenceMeasurementToken | InitAccessorDeclaration | L42–42 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceMeasurementToken.init |
| OriginalSource | PropertyDeclaration | L43–43 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.OriginalSource |
| get_OriginalSource | GetAccessorDeclaration | L43–43 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.OriginalSource.get |
| set_OriginalSource | InitAccessorDeclaration | L43–43 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.OriginalSource.init |
| CopiedFromKey | PropertyDeclaration | L45–45 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CopiedFromKey |
| get_CopiedFromKey | GetAccessorDeclaration | L45–45 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CopiedFromKey.get |
| set_CopiedFromKey | InitAccessorDeclaration | L45–45 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CopiedFromKey.init |
| ReferenceValueKind | PropertyDeclaration | L46–46 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueKind |
| get_ReferenceValueKind | GetAccessorDeclaration | L46–46 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueKind.get |
| set_ReferenceValueKind | InitAccessorDeclaration | L46–46 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueKind.init |
| ReferenceValueSource | PropertyDeclaration | L47–47 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueSource |
| get_ReferenceValueSource | GetAccessorDeclaration | L47–47 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueSource.get |
| set_ReferenceValueSource | InitAccessorDeclaration | L47–47 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueSource.init |
| BasisRevisionId | PropertyDeclaration | L48–48 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.BasisRevisionId |
| get_BasisRevisionId | GetAccessorDeclaration | L48–48 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.BasisRevisionId.get |
| set_BasisRevisionId | InitAccessorDeclaration | L48–48 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.BasisRevisionId.init |
| ReferenceValueProof | PropertyDeclaration | L49–49 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueProof |
| get_ReferenceValueProof | GetAccessorDeclaration | L49–49 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueProof.get |
| set_ReferenceValueProof | InitAccessorDeclaration | L49–49 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueProof.init |
| RecipeId | PropertyDeclaration | L56–56 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.RecipeId |
| get_RecipeId | GetAccessorDeclaration | L56–56 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.RecipeId.get |
| set_RecipeId | InitAccessorDeclaration | L56–56 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.RecipeId.init |
| OriginalSource | PropertyDeclaration | L57–57 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.OriginalSource |
| get_OriginalSource | GetAccessorDeclaration | L57–57 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.OriginalSource.get |
| set_OriginalSource | InitAccessorDeclaration | L57–57 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.OriginalSource.init |
| SubjectPointKey | PropertyDeclaration | L65–65 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.SubjectPointKey |
| get_SubjectPointKey | GetAccessorDeclaration | L65–65 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.SubjectPointKey.get |
| set_SubjectPointKey | InitAccessorDeclaration | L65–65 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.SubjectPointKey.init |
| OriginalSource | PropertyDeclaration | L66–66 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.OriginalSource |
| get_OriginalSource | GetAccessorDeclaration | L66–66 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.OriginalSource.get |
| set_OriginalSource | InitAccessorDeclaration | L66–66 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.OriginalSource.init |
| ObservedSource | PropertyDeclaration | L67–67 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedSource |
| get_ObservedSource | GetAccessorDeclaration | L67–67 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedSource.get |
| set_ObservedSource | InitAccessorDeclaration | L67–67 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedSource.init |
| ObservedCoordinateSignature | PropertyDeclaration | L68–68 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedCoordinateSignature |
| get_ObservedCoordinateSignature | GetAccessorDeclaration | L68–68 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedCoordinateSignature.get |
| set_ObservedCoordinateSignature | InitAccessorDeclaration | L68–68 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedCoordinateSignature.init |
| ObservedValueProof | PropertyDeclaration | L69–69 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedValueProof |
| get_ObservedValueProof | GetAccessorDeclaration | L69–69 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedValueProof.get |
| set_ObservedValueProof | InitAccessorDeclaration | L69–69 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedValueProof.init |
| ValueProof | PropertyDeclaration | L70–70 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ValueProof |
| get_ValueProof | GetAccessorDeclaration | L70–70 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ValueProof.get |
| set_ValueProof | InitAccessorDeclaration | L70–70 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ValueProof.init |
| Row | PropertyDeclaration | L80–80 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Row |
| get_Row | GetAccessorDeclaration | L80–80 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Row.get |
| set_Row | InitAccessorDeclaration | L80–80 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Row.init |
| Column | PropertyDeclaration | L81–81 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Column |
| get_Column | GetAccessorDeclaration | L81–81 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Column.get |
| set_Column | InitAccessorDeclaration | L81–81 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Column.init |
| Masked | PropertyDeclaration | L82–82 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Masked |
| get_Masked | GetAccessorDeclaration | L82–82 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Masked.get |
| set_Masked | InitAccessorDeclaration | L82–82 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Masked.init |
| IsMeasurementOffsetInitialized | PropertyDeclaration | L83–84 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementOffsetInitialized |
| get_IsMeasurementOffsetInitialized | GetAccessorDeclaration | L84–84 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementOffsetInitialized.get |
| set_IsMeasurementOffsetInitialized | InitAccessorDeclaration | L84–84 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementOffsetInitialized.init |
| HasAppliedOffsetEvidence | PropertyDeclaration | L86–87 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasAppliedOffsetEvidence |
| get_HasAppliedOffsetEvidence | GetAccessorDeclaration | L87–87 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasAppliedOffsetEvidence.get |
| set_HasAppliedOffsetEvidence | InitAccessorDeclaration | L87–87 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasAppliedOffsetEvidence.init |
| IsMeasurementStateCleared | PropertyDeclaration | L89–90 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementStateCleared |
| get_IsMeasurementStateCleared | GetAccessorDeclaration | L90–90 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementStateCleared.get |
| set_IsMeasurementStateCleared | InitAccessorDeclaration | L90–90 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementStateCleared.init |
| StateCopySource | PropertyDeclaration | L91–92 | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.StateCopySource |
| get_StateCopySource | GetAccessorDeclaration | L92–92 | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.StateCopySource.get |
| set_StateCopySource | InitAccessorDeclaration | L92–92 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.StateCopySource.init |
| OperatorResult | PropertyDeclaration | L93–94 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OperatorResult |
| get_OperatorResult | GetAccessorDeclaration | L94–94 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OperatorResult.get |
| set_OperatorResult | InitAccessorDeclaration | L94–94 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OperatorResult.init |
| ArchivedOperatorResult | PropertyDeclaration | L96–97 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ArchivedOperatorResult |
| get_ArchivedOperatorResult | GetAccessorDeclaration | L97–97 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ArchivedOperatorResult.get |
| set_ArchivedOperatorResult | InitAccessorDeclaration | L97–97 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ArchivedOperatorResult.init |
| MeasurementStateChangedAt | PropertyDeclaration | L99–100 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementStateChangedAt |
| get_MeasurementStateChangedAt | GetAccessorDeclaration | L100–100 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementStateChangedAt.get |
| set_MeasurementStateChangedAt | InitAccessorDeclaration | L100–100 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementStateChangedAt.init |
| Judge | PropertyDeclaration | L101–101 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Judge |
| get_Judge | GetAccessorDeclaration | L101–101 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Judge.get |
| set_Judge | InitAccessorDeclaration | L101–101 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Judge.init |
| Source | PropertyDeclaration | L102–102 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Source |
| get_Source | GetAccessorDeclaration | L102–102 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Source.get |
| set_Source | InitAccessorDeclaration | L102–102 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Source.init |
| ErrorXUm | PropertyDeclaration | L103–103 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorXUm |
| get_ErrorXUm | GetAccessorDeclaration | L103–103 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorXUm.get |
| set_ErrorXUm | InitAccessorDeclaration | L103–103 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorXUm.init |
| ErrorYUm | PropertyDeclaration | L104–104 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorYUm |
| get_ErrorYUm | GetAccessorDeclaration | L104–104 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorYUm.get |
| set_ErrorYUm | InitAccessorDeclaration | L104–104 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorYUm.init |
| OriginalMeasurement | PropertyDeclaration | L105–105 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OriginalMeasurement |
| get_OriginalMeasurement | GetAccessorDeclaration | L105–105 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OriginalMeasurement.get |
| set_OriginalMeasurement | InitAccessorDeclaration | L105–105 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OriginalMeasurement.init |
| AdoptedFileMeasurement | PropertyDeclaration | L111–112 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.AdoptedFileMeasurement |
| get_AdoptedFileMeasurement | GetAccessorDeclaration | L112–112 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.AdoptedFileMeasurement.get |
| set_AdoptedFileMeasurement | InitAccessorDeclaration | L112–112 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.AdoptedFileMeasurement.init |
| ProxySource | PropertyDeclaration | L113–113 | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ProxySource |
| get_ProxySource | GetAccessorDeclaration | L113–113 | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ProxySource.get |
| set_ProxySource | InitAccessorDeclaration | L113–113 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ProxySource.init |
| MeasurementVersion | PropertyDeclaration | L114–114 | long Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementVersion |
| get_MeasurementVersion | GetAccessorDeclaration | L114–114 | long Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementVersion.get |
| set_MeasurementVersion | InitAccessorDeclaration | L114–114 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementVersion.init |
| ExternalObservedAt | PropertyDeclaration | L116–116 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ExternalObservedAt |
| get_ExternalObservedAt | GetAccessorDeclaration | L116–116 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ExternalObservedAt.get |
| set_ExternalObservedAt | InitAccessorDeclaration | L116–116 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ExternalObservedAt.init |
| OffsetKey | PropertyDeclaration | L117–117 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OffsetKey |
| HasFiniteError | PropertyDeclaration | L118–118 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasFiniteError |
| IsDirectMeasurement | PropertyDeclaration | L120–120 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsDirectMeasurement |
| CorrectionMeasurement | PropertyDeclaration | L121–122 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.CorrectionMeasurement |
| Draft | EnumMemberDeclaration | L125–125 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Draft |
| Validated | EnumMemberDeclaration | L125–125 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Validated |
| Invalid | EnumMemberDeclaration | L125–125 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Invalid |
| Applying | EnumMemberDeclaration | L125–125 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Applying |
| Applied | EnumMemberDeclaration | L125–125 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Applied |
| Move | EnumMemberDeclaration | L126–126 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.Move |
| Measure | EnumMemberDeclaration | L126–126 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.Measure |
| MoveMeasure | EnumMemberDeclaration | L126–126 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.MoveMeasure |
| Flying | EnumMemberDeclaration | L126–126 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.Flying |
| MeasureAndCorrect | EnumMemberDeclaration | L126–126 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.MeasureAndCorrect |
| Running | EnumMemberDeclaration | L127–127 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Running |
| Completed | EnumMemberDeclaration | L127–127 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Completed |
| Stopped | EnumMemberDeclaration | L127–127 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Stopped |
| Error | EnumMemberDeclaration | L127–127 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Error |
| CorrectionBlocked | EnumMemberDeclaration | L127–127 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.CorrectionBlocked |
| Replace | EnumMemberDeclaration | L128–128 | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE.Replace |
| Accumulate | EnumMemberDeclaration | L128–128 | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE.Accumulate |
| IsOffsetReplacement | PropertyDeclaration | L144–145 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsOffsetReplacement |
| get_IsOffsetReplacement | GetAccessorDeclaration | L145–145 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsOffsetReplacement.get |
| set_IsOffsetReplacement | InitAccessorDeclaration | L145–145 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsOffsetReplacement.init |
| IsMeasurementReplacement | PropertyDeclaration | L147–148 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementReplacement |
| get_IsMeasurementReplacement | GetAccessorDeclaration | L148–148 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementReplacement.get |
| set_IsMeasurementReplacement | InitAccessorDeclaration | L148–148 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementReplacement.init |
| ReplacementCellNo | PropertyDeclaration | L150–151 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.ReplacementCellNo |
| get_ReplacementCellNo | GetAccessorDeclaration | L151–151 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.ReplacementCellNo.get |
| set_ReplacementCellNo | InitAccessorDeclaration | L151–151 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.ReplacementCellNo.init |
| InitializeAllReviewRows | PropertyDeclaration | L153–154 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializeAllReviewRows |
| get_InitializeAllReviewRows | GetAccessorDeclaration | L154–154 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializeAllReviewRows.get |
| set_InitializeAllReviewRows | InitAccessorDeclaration | L154–154 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializeAllReviewRows.init |
| InitializationOffsetKeys | PropertyDeclaration | L155–155 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationOffsetKeys |
| get_InitializationOffsetKeys | GetAccessorDeclaration | L155–155 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationOffsetKeys.get |
| set_InitializationOffsetKeys | InitAccessorDeclaration | L155–155 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationOffsetKeys.init |
| InitializedOffsetKeys | PropertyDeclaration | L156–156 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializedOffsetKeys |
| get_InitializedOffsetKeys | GetAccessorDeclaration | L156–156 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializedOffsetKeys.get |
| set_InitializedOffsetKeys | InitAccessorDeclaration | L156–156 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializedOffsetKeys.init |
| InitializationCellNos | PropertyDeclaration | L157–157 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationCellNos |
| get_InitializationCellNos | GetAccessorDeclaration | L157–157 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationCellNos.get |
| set_InitializationCellNos | InitAccessorDeclaration | L157–157 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationCellNos.init |
| IsMeasurementOffsetInitialization | PropertyDeclaration | L158–159 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementOffsetInitialization |
| IsMeasurementReplacement | PropertyDeclaration | L170–170 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.IsMeasurementReplacement |
| get_IsMeasurementReplacement | GetAccessorDeclaration | L170–170 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.IsMeasurementReplacement.get |
| set_IsMeasurementReplacement | InitAccessorDeclaration | L170–170 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.IsMeasurementReplacement.init |
| OriginReferenceKey | PropertyDeclaration | L171–171 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.OriginReferenceKey |
| get_OriginReferenceKey | GetAccessorDeclaration | L171–171 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.OriginReferenceKey.get |
| set_OriginReferenceKey | InitAccessorDeclaration | L171–171 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.OriginReferenceKey.init |
| ReferenceValueToken | PropertyDeclaration | L172–172 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueToken |
| get_ReferenceValueToken | GetAccessorDeclaration | L172–172 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueToken.get |
| set_ReferenceValueToken | InitAccessorDeclaration | L172–172 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueToken.init |
| ReferenceValueKind | PropertyDeclaration | L173–173 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueKind |
| get_ReferenceValueKind | GetAccessorDeclaration | L173–173 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueKind.get |
| set_ReferenceValueKind | InitAccessorDeclaration | L173–173 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueKind.init |
| ReferenceValueSource | PropertyDeclaration | L174–174 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueSource |
| get_ReferenceValueSource | GetAccessorDeclaration | L174–174 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueSource.get |
| set_ReferenceValueSource | InitAccessorDeclaration | L174–174 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueSource.init |
| BasisRevisionId | PropertyDeclaration | L175–175 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.BasisRevisionId |
| get_BasisRevisionId | GetAccessorDeclaration | L175–175 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.BasisRevisionId.get |
| set_BasisRevisionId | InitAccessorDeclaration | L175–175 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.BasisRevisionId.init |
| IsMeasurementReplacement | PropertyDeclaration | L184–184 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW.IsMeasurementReplacement |
| get_IsMeasurementReplacement | GetAccessorDeclaration | L184–184 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW.IsMeasurementReplacement.get |
| set_IsMeasurementReplacement | InitAccessorDeclaration | L184–184 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW.IsMeasurementReplacement.init |
| IsOffsetReplacement | PropertyDeclaration | L193–193 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsOffsetReplacement |
| get_IsOffsetReplacement | GetAccessorDeclaration | L193–193 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsOffsetReplacement.get |
| set_IsOffsetReplacement | InitAccessorDeclaration | L193–193 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsOffsetReplacement.init |
| IsMeasurementReplacement | PropertyDeclaration | L194–195 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementReplacement |
| get_IsMeasurementReplacement | GetAccessorDeclaration | L195–195 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementReplacement.get |
| set_IsMeasurementReplacement | InitAccessorDeclaration | L195–195 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementReplacement.init |
| ReplacementCellNo | PropertyDeclaration | L196–197 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ReplacementCellNo |
| get_ReplacementCellNo | GetAccessorDeclaration | L197–197 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ReplacementCellNo.get |
| set_ReplacementCellNo | InitAccessorDeclaration | L197–197 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ReplacementCellNo.init |
| InitializeAllReviewRows | PropertyDeclaration | L198–198 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializeAllReviewRows |
| get_InitializeAllReviewRows | GetAccessorDeclaration | L198–198 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializeAllReviewRows.get |
| set_InitializeAllReviewRows | InitAccessorDeclaration | L198–198 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializeAllReviewRows.init |
| InitializationOffsetKeys | PropertyDeclaration | L199–199 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationOffsetKeys |
| get_InitializationOffsetKeys | GetAccessorDeclaration | L199–199 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationOffsetKeys.get |
| set_InitializationOffsetKeys | InitAccessorDeclaration | L199–199 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationOffsetKeys.init |
| InitializedOffsetKeys | PropertyDeclaration | L200–200 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializedOffsetKeys |
| get_InitializedOffsetKeys | GetAccessorDeclaration | L200–200 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializedOffsetKeys.get |
| set_InitializedOffsetKeys | InitAccessorDeclaration | L200–200 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializedOffsetKeys.init |
| InitializationCellNos | PropertyDeclaration | L201–201 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationCellNos |
| get_InitializationCellNos | GetAccessorDeclaration | L201–201 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationCellNos.get |
| set_InitializationCellNos | InitAccessorDeclaration | L201–201 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationCellNos.init |
| IsMeasurementOffsetInitialization | PropertyDeclaration | L202–202 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementOffsetInitialization |
| ConsumedMeasurements | PropertyDeclaration | L208–209 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ConsumedMeasurements |
| get_ConsumedMeasurements | GetAccessorDeclaration | L208–208 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ConsumedMeasurements.get |
| set_ConsumedMeasurements | InitAccessorDeclaration | L208–208 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ConsumedMeasurements.init |
| InitializedOffsetKeys | PropertyDeclaration | L217–217 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializedOffsetKeys |
| get_InitializedOffsetKeys | GetAccessorDeclaration | L217–217 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializedOffsetKeys.get |
| set_InitializedOffsetKeys | InitAccessorDeclaration | L217–217 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializedOffsetKeys.init |
| TargetHistoryIndex | PropertyDeclaration | L218–218 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.TargetHistoryIndex |
| get_TargetHistoryIndex | GetAccessorDeclaration | L218–218 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.TargetHistoryIndex.get |
| set_TargetHistoryIndex | InitAccessorDeclaration | L218–218 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.TargetHistoryIndex.init |
| IsRedo | PropertyDeclaration | L219–219 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.IsRedo |
| get_IsRedo | GetAccessorDeclaration | L219–219 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.IsRedo.get |
| set_IsRedo | InitAccessorDeclaration | L219–219 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.IsRedo.init |
| InitializationOffsetKeys | PropertyDeclaration | L221–221 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializationOffsetKeys |
| get_InitializationOffsetKeys | GetAccessorDeclaration | L221–221 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializationOffsetKeys.get |
| set_InitializationOffsetKeys | InitAccessorDeclaration | L221–221 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializationOffsetKeys.init |
| ConsumedMeasurements | PropertyDeclaration | L223–224 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.ConsumedMeasurements |
| get_ConsumedMeasurements | GetAccessorDeclaration | L223–223 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.ConsumedMeasurements.get |
| set_ConsumedMeasurements | InitAccessorDeclaration | L223–223 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.ConsumedMeasurements.init |
| ExcludedNumeric | PropertyDeclaration | L232–232 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ExcludedNumeric |
| get_ExcludedNumeric | GetAccessorDeclaration | L232–232 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ExcludedNumeric.get |
| set_ExcludedNumeric | InitAccessorDeclaration | L232–232 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ExcludedNumeric.init |
| InitializedOffsetKeys | PropertyDeclaration | L240–240 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION.InitializedOffsetKeys |
| get_InitializedOffsetKeys | GetAccessorDeclaration | L240–240 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION.InitializedOffsetKeys.get |
| set_InitializedOffsetKeys | InitAccessorDeclaration | L240–240 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION.InitializedOffsetKeys.init |
| ScannerXMm | PropertyDeclaration | L259–259 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerXMm |
| get_ScannerXMm | GetAccessorDeclaration | L259–259 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerXMm.get |
| set_ScannerXMm | InitAccessorDeclaration | L259–259 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerXMm.init |
| ScannerYMm | PropertyDeclaration | L260–260 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerYMm |
| get_ScannerYMm | GetAccessorDeclaration | L260–260 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerYMm.get |
| set_ScannerYMm | InitAccessorDeclaration | L260–260 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerYMm.init |
| ManualInspectionFieldEvaluator | DelegateDeclaration | L262–263 | Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator |
| OperatorResult | PropertyDeclaration | L274–275 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_WORKING_STATE.OperatorResult |
| get_OperatorResult | GetAccessorDeclaration | L275–275 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_WORKING_STATE.OperatorResult.get |
| set_OperatorResult | InitAccessorDeclaration | L275–275 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_WORKING_STATE.OperatorResult.init |
| OffsetEditPreviousCandidate | PropertyDeclaration | L294–295 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE? Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetEditPreviousCandidate |
| get_OffsetEditPreviousCandidate | GetAccessorDeclaration | L295–295 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE? Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetEditPreviousCandidate.get |
| set_OffsetEditPreviousCandidate | InitAccessorDeclaration | L295–295 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetEditPreviousCandidate.init |
| History | PropertyDeclaration | L296–296 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.History |
| get_History | GetAccessorDeclaration | L296–296 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.History.get |
| set_History | InitAccessorDeclaration | L296–296 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.History.init |
| CandidateBackups | PropertyDeclaration | L297–297 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.CandidateBackups |
| get_CandidateBackups | GetAccessorDeclaration | L297–297 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.CandidateBackups.get |
| set_CandidateBackups | InitAccessorDeclaration | L297–297 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.CandidateBackups.init |
| ConsumedMeasurementHistory | PropertyDeclaration | L298–298 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.ConsumedMeasurementHistory |
| get_ConsumedMeasurementHistory | GetAccessorDeclaration | L298–298 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.ConsumedMeasurementHistory.get |
| set_ConsumedMeasurementHistory | InitAccessorDeclaration | L298–298 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.ConsumedMeasurementHistory.init |
| OffsetTimelineRevisionIds | PropertyDeclaration | L300–300 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetTimelineRevisionIds |
| get_OffsetTimelineRevisionIds | GetAccessorDeclaration | L300–300 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetTimelineRevisionIds.get |
| set_OffsetTimelineRevisionIds | InitAccessorDeclaration | L300–300 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetTimelineRevisionIds.init |
| OffsetHistoryCursor | PropertyDeclaration | L302–302 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetHistoryCursor |
| get_OffsetHistoryCursor | GetAccessorDeclaration | L302–302 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetHistoryCursor.get |
| set_OffsetHistoryCursor | InitAccessorDeclaration | L302–302 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetHistoryCursor.init |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Zero` · L8–8

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.Zero |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:209:RecordStructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(0, 0) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsFinite` · L9–9

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.IsFinite |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:209:RecordStructDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 9 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 9 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(XUm) |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(YUm) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LineageValid` · L15–15

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.LineageValid |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:532:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_LineageValid` · L15–15

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.LineageValid.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:532:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_LineageValid` · L15–15

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.LineageValid.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:532:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SourceResultPath` · L16–16

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.SourceResultPath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:532:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SourceResultPath` · L16–16

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.SourceResultPath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:532:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SourceResultPath` · L16–16

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.SourceResultPath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:532:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScannerErrorXUm` · L31–31

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScannerErrorXUm` · L31–31

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScannerErrorXUm` · L31–31

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScannerErrorYUm` · L32–32

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScannerErrorYUm` · L32–32

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScannerErrorYUm` · L32–32

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ScannerErrorYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RawData` · L33–33

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.RawData |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RawData` · L33–33

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.RawData.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RawData` · L33–33

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L33-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.RawData.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasuredAt` · L34–34

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.MeasuredAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasuredAt` · L34–34

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.MeasuredAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasuredAt` · L34–34

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:34–34](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L34-L34)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.MeasuredAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1306:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CoordinateSignature` · L41–41

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CoordinateSignature |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CoordinateSignature` · L41–41

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CoordinateSignature.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CoordinateSignature` · L41–41

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L41-L41)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CoordinateSignature.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceMeasurementToken` · L42–42

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceMeasurementToken |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceMeasurementToken` · L42–42

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceMeasurementToken.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceMeasurementToken` · L42–42

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L42-L42)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceMeasurementToken.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalSource` · L43–43

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.OriginalSource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginalSource` · L43–43

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.OriginalSource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginalSource` · L43–43

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:43–43](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L43-L43)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.OriginalSource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CopiedFromKey` · L45–45

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CopiedFromKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Historical immediate copy source at CopiedAt; not a live value dependency.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CopiedFromKey` · L45–45

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CopiedFromKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CopiedFromKey` · L45–45

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L45-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.CopiedFromKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueKind` · L46–46

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueKind |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueKind` · L46–46

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueKind.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueKind` · L46–46

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:46–46](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L46-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueKind.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueSource` · L47–47

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueSource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueSource` · L47–47

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueSource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueSource` · L47–47

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L47-L47)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueSource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BasisRevisionId` · L48–48

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.BasisRevisionId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BasisRevisionId` · L48–48

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.BasisRevisionId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BasisRevisionId` · L48–48

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:48–48](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L48-L48)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.BasisRevisionId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueProof` · L49–49

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueProof |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueProof` · L49–49

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueProof.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueProof` · L49–49

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L49-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY.ReferenceValueProof.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:1723:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RecipeId` · L56–56

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.RecipeId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:2630:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RecipeId` · L56–56

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.RecipeId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:2630:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RecipeId` · L56–56

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L56-L56)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.RecipeId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:2630:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalSource` · L57–57

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.OriginalSource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:2630:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginalSource` · L57–57

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.OriginalSource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:2630:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginalSource` · L57–57

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L57-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY.OriginalSource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:2630:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SubjectPointKey` · L65–65

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.SubjectPointKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SubjectPointKey` · L65–65

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.SubjectPointKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SubjectPointKey` · L65–65

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.SubjectPointKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalSource` · L66–66

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.OriginalSource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginalSource` · L66–66

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.OriginalSource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginalSource` · L66–66

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L66-L66)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.OriginalSource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ObservedSource` · L67–67

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedSource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ObservedSource` · L67–67

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedSource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ObservedSource` · L67–67

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:67–67](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L67-L67)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedSource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ObservedCoordinateSignature` · L68–68

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedCoordinateSignature |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ObservedCoordinateSignature` · L68–68

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedCoordinateSignature.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ObservedCoordinateSignature` · L68–68

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L68-L68)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedCoordinateSignature.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ObservedValueProof` · L69–69

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedValueProof |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ObservedValueProof` · L69–69

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedValueProof.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ObservedValueProof` · L69–69

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ObservedValueProof.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ValueProof` · L70–70

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ValueProof |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ValueProof` · L70–70

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ValueProof.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ValueProof` · L70–70

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT.ValueProof.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3032:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Row` · L80–80

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Row |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Row` · L80–80

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Row.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Row` · L80–80

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Row.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Column` · L81–81

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Column |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Column` · L81–81

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Column.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Column` · L81–81

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Column.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Masked` · L82–82

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Masked |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Masked` · L82–82

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Masked.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Masked` · L82–82

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Masked.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementOffsetInitialized` · L83–84

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:83–84](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L83-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementOffsetInitialized |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementOffsetInitialized` · L84–84

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementOffsetInitialized.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementOffsetInitialized` · L84–84

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementOffsetInitialized.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasAppliedOffsetEvidence` · L86–87

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:86–87](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L86-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasAppliedOffsetEvidence |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>True only when the host confirms a persisted, non-Init Review offset row.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_HasAppliedOffsetEvidence` · L87–87

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasAppliedOffsetEvidence.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_HasAppliedOffsetEvidence` · L87–87

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasAppliedOffsetEvidence.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementStateCleared` · L89–90

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:89–90](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L89-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementStateCleared |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Captured absence in the working result only; active B and the physical Init state stay unchanged.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementStateCleared` · L90–90

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementStateCleared.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementStateCleared` · L90–90

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsMeasurementStateCleared.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateCopySource` · L91–92

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:91–92](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L91-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.StateCopySource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StateCopySource` · L92–92

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.StateCopySource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_StateCopySource` · L92–92

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.StateCopySource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OperatorResult` · L93–94

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:93–94](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L93-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OperatorResult |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OperatorResult` · L94–94

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OperatorResult.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OperatorResult` · L94–94

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:94–94](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L94-L94)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OperatorResult.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ArchivedOperatorResult` · L96–97

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:96–97](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L96-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ArchivedOperatorResult |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Informational previous acknowledgement after an external basis change; never correction authority.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ArchivedOperatorResult` · L97–97

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ArchivedOperatorResult.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ArchivedOperatorResult` · L97–97

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L97-L97)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ArchivedOperatorResult.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementStateChangedAt` · L99–100

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:99–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L99-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementStateChangedAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Logical working-state ordering boundary, not a camera measurement timestamp.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementStateChangedAt` · L100–100

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementStateChangedAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementStateChangedAt` · L100–100

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementStateChangedAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Judge` · L101–101

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Judge |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Judge` · L101–101

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Judge.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Judge` · L101–101

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L101-L101)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Judge.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Source` · L102–102

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Source |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Source` · L102–102

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Source.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Source` · L102–102

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L102-L102)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.Source.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ErrorXUm` · L103–103

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorXUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ErrorXUm` · L103–103

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorXUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ErrorXUm` · L103–103

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L103-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorXUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ErrorYUm` · L104–104

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorYUm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ErrorYUm` · L104–104

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorYUm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ErrorYUm` · L104–104

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ErrorYUm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginalMeasurement` · L105–105

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OriginalMeasurement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginalMeasurement` · L105–105

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OriginalMeasurement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginalMeasurement` · L105–105

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OriginalMeasurement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AdoptedFileMeasurement` · L111–112

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:111–112](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L111-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.AdoptedFileMeasurement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// A file value explicitly adopted for this current workspace. This is a separate import receipt,
    /// never a fabricated camera-original packet; EDITED/MANUAL originals may remain unknown.
    /// Automatic external-file observations do not receive this receipt.
    /// </summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AdoptedFileMeasurement` · L112–112

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.AdoptedFileMeasurement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_AdoptedFileMeasurement` · L112–112

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L112-L112)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.AdoptedFileMeasurement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ProxySource` · L113–113

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ProxySource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ProxySource` · L113–113

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ProxySource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ProxySource` · L113–113

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:113–113](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L113-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ProxySource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_PROXY? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasurementVersion` · L114–114

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementVersion |
| 접근/수식자 | Public / public |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasurementVersion` · L114–114

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementVersion.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasurementVersion` · L114–114

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L114-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.MeasurementVersion.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | long | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExternalObservedAt` · L116–116

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ExternalObservedAt |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>External file observation time, including EDITED values whose original raw is unknown.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExternalObservedAt` · L116–116

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ExternalObservedAt.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ExternalObservedAt` · L116–116

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L116-L116)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ExternalObservedAt.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetKey` · L117–117

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:117–117](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L117-L117)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.OffsetKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `HasFiniteError` · L118–118

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:118–118](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L118-L118)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.HasFiniteError |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 118 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 118 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(x) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(y) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsDirectMeasurement` · L120–120

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L120-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.IsDirectMeasurement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Correction eligibility includes an explicit file receipt; this does not relabel camera originals.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CorrectionMeasurement` · L121–122

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:121–122](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L121-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.CorrectionMeasurement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:3932:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 122 | conditional-expression | 조건에 따라 결과식을 선택합니다: Source == "IMPORTED" ? AdoptedFileMeasurement : OriginalMeasurement ?? AdoptedFileMeasurement |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Draft` · L125–125

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Draft |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7784:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Validated` · L125–125

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Validated |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7784:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Invalid` · L125–125

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Invalid |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7784:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Applying` · L125–125

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Applying |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7784:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Applied` · L125–125

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE.Applied |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_CANDIDATE_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7784:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Move` · L126–126

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.Move |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7872:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Measure` · L126–126

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.Measure |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7872:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MoveMeasure` · L126–126

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.MoveMeasure |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7872:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Flying` · L126–126

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.Flying |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7872:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `MeasureAndCorrect` · L126–126

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L126-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND.MeasureAndCorrect |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7872:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Running` · L127–127

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Running |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7968:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Completed` · L127–127

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Completed |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7968:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Stopped` · L127–127

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Stopped |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7968:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Error` · L127–127

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.Error |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7968:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `CorrectionBlocked` · L127–127

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L127-L127)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE.CorrectionBlocked |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_STATE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:7968:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Replace` · L128–128

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE.Replace |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8065:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Accumulate` · L128–128

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L128-L128)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE.Accumulate |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.EN_MANUAL_RESULT_OFFSET_MODE |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8065:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetReplacement` · L144–145

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:144–145](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L144-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsOffsetReplacement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOffsetReplacement` · L145–145

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L145-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsOffsetReplacement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsOffsetReplacement` · L145–145

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L145-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsOffsetReplacement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementReplacement` · L147–148

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:147–148](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L147-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementReplacement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Manual residual policy: F = current B + validated measurement XY. Historical serialized flag name is retained.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementReplacement` · L148–148

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementReplacement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementReplacement` · L148–148

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L148-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementReplacement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReplacementCellNo` · L150–151

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:150–151](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L150-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.ReplacementCellNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>A staged file/Init edit affects this Cell only; every outside row is exact OFFSET_KEEP.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReplacementCellNo` · L151–151

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L151-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.ReplacementCellNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReplacementCellNo` · L151–151

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:151–151](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L151-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.ReplacementCellNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializeAllReviewRows` · L153–154

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:153–154](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L153-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializeAllReviewRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Explicit zero initialization. Imported absolute maps are replacements but are not Init.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializeAllReviewRows` · L154–154

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L154-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializeAllReviewRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializeAllReviewRows` · L154–154

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L154-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializeAllReviewRows.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializationOffsetKeys` · L155–155

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L155-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializationOffsetKeys` · L155–155

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L155-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationOffsetKeys` · L155–155

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:155–155](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L155-L155)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializedOffsetKeys` · L156–156

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializedOffsetKeys` · L156–156

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializedOffsetKeys` · L156–156

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L156-L156)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializedOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializationCellNos` · L157–157

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L157-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationCellNos |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializationCellNos` · L157–157

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L157-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationCellNos.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationCellNos` · L157–157

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L157-L157)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.InitializationCellNos.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementOffsetInitialization` · L158–159

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:158–159](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L158-L159)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE.IsMeasurementOffsetInitialization |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:8627:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementReplacement` · L170–170

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L170-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.IsMeasurementReplacement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementReplacement` · L170–170

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L170-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.IsMeasurementReplacement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementReplacement` · L170–170

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:170–170](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L170-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.IsMeasurementReplacement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OriginReferenceKey` · L171–171

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L171-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.OriginReferenceKey |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OriginReferenceKey` · L171–171

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L171-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.OriginReferenceKey.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OriginReferenceKey` · L171–171

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L171-L171)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.OriginReferenceKey.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueToken` · L172–172

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L172-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueToken |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueToken` · L172–172

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L172-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueToken.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueToken` · L172–172

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L172-L172)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueToken.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueKind` · L173–173

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:173–173](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L173-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueKind |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueKind` · L173–173

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:173–173](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L173-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueKind.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueKind` · L173–173

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:173–173](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L173-L173)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueKind.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceValueSource` · L174–174

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L174-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueSource |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceValueSource` · L174–174

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L174-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueSource.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceValueSource` · L174–174

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L174-L174)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.ReferenceValueSource.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `BasisRevisionId` · L175–175

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L175-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.BasisRevisionId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_BasisRevisionId` · L175–175

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L175-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.BasisRevisionId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_BasisRevisionId` · L175–175

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L175-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_COPY_PREVIEW.BasisRevisionId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:10528:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementReplacement` · L184–184

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L184-L184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW.IsMeasurementReplacement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11417:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementReplacement` · L184–184

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L184-L184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW.IsMeasurementReplacement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11417:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementReplacement` · L184–184

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L184-L184)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_STATE_COPY_PREVIEW.IsMeasurementReplacement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11417:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsOffsetReplacement` · L193–193

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L193-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsOffsetReplacement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsOffsetReplacement` · L193–193

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L193-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsOffsetReplacement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsOffsetReplacement` · L193–193

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:193–193](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L193-L193)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsOffsetReplacement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementReplacement` · L194–195

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:194–195](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L194-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementReplacement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsMeasurementReplacement` · L195–195

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L195-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementReplacement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsMeasurementReplacement` · L195–195

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L195-L195)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementReplacement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReplacementCellNo` · L196–197

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:196–197](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L196-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ReplacementCellNo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReplacementCellNo` · L197–197

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ReplacementCellNo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReplacementCellNo` · L197–197

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L197-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ReplacementCellNo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializeAllReviewRows` · L198–198

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializeAllReviewRows |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializeAllReviewRows` · L198–198

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializeAllReviewRows.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializeAllReviewRows` · L198–198

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L198-L198)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializeAllReviewRows.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializationOffsetKeys` · L199–199

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L199-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializationOffsetKeys` · L199–199

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L199-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationOffsetKeys` · L199–199

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L199-L199)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializedOffsetKeys` · L200–200

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L200-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializedOffsetKeys` · L200–200

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L200-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializedOffsetKeys` · L200–200

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L200-L200)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializedOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializationCellNos` · L201–201

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L201-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationCellNos |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializationCellNos` · L201–201

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L201-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<int> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationCellNos.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<int> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationCellNos` · L201–201

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L201-L201)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.InitializationCellNos.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<int> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsMeasurementOffsetInitialization` · L202–202

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L202-L202)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.IsMeasurementOffsetInitialization |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L208–209

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:208–209](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L208-L209)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>
    /// Opaque native raw tokens whose Shot correction basis is consumed by this write, including Beam
    /// siblings. Durable storage also records nonempty driving row tokens for measured/copied residuals.
    /// A previously consumed companion token must not block a new driving measurement of its sibling.
    /// </summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 209 | new ReadOnlyDictionary<string, string> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, string>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, string>) |
| 209 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string, string>(new Dictionary<string, string>(StringComparer.Ordinal)) |
| 209 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ConsumedMeasurements` · L208–208

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L208-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ConsumedMeasurements.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ConsumedMeasurements` · L208–208

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L208-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_APPLY_SNAPSHOT.ConsumedMeasurements.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:11809:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializedOffsetKeys` · L217–217

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L217-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Zero values alone cannot distinguish initialized rows from a real zero measurement.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializedOffsetKeys` · L217–217

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L217-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializedOffsetKeys` · L217–217

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L217-L217)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializedOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TargetHistoryIndex` · L218–218

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L218-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.TargetHistoryIndex |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_TargetHistoryIndex` · L218–218

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L218-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.TargetHistoryIndex.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_TargetHistoryIndex` · L218–218

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L218-L218)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.TargetHistoryIndex.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsRedo` · L219–219

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L219-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.IsRedo |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsRedo` · L219–219

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L219-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.IsRedo.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_IsRedo` · L219–219

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L219-L219)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.IsRedo.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializationOffsetKeys` · L221–221

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L221-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializationOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Only restored empty states whose basis changed need a renewed CSV reset boundary.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializationOffsetKeys` · L221–221

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L221-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializationOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializationOffsetKeys` · L221–221

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:221–221](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L221-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.InitializationOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurements` · L223–224

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:223–224](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L223-L224)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.ConsumedMeasurements |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Old-basis observations invalidated by this restore, persisted before the in-memory commit.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 224 | new ReadOnlyDictionary<string, string> | resolved | System.Collections.ObjectModel.ReadOnlyDictionary<string, string>.ReadOnlyDictionary(System.Collections.Generic.IDictionary<string, string>) |
| 224 | new Dictionary<string, string> | resolved | System.Collections.Generic.Dictionary<string, string>.Dictionary(System.Collections.Generic.IEqualityComparer<string>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ReadOnlyDictionary<string, string>(new Dictionary<string, string>(StringComparer.Ordinal)) |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, string>(StringComparer.Ordinal) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ConsumedMeasurements` · L223–223

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L223-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, string> Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.ConsumedMeasurements.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ConsumedMeasurements` · L223–223

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:223–223](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L223-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_RESTORE_SNAPSHOT.ConsumedMeasurements.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13510:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExcludedNumeric` · L232–232

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ExcludedNumeric |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:14647:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ExcludedNumeric` · L232–232

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ExcludedNumeric.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:14647:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ExcludedNumeric` · L232–232

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:232–232](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L232-L232)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_BULK_PREVIEW.ExcludedNumeric.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:14647:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitializedOffsetKeys` · L240–240

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION.InitializedOffsetKeys |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:14940:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Saved initialization state for this revision, independent of later unsaved measurements.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitializedOffsetKeys` · L240–240

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION.InitializedOffsetKeys.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:14940:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitializedOffsetKeys` · L240–240

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L240-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_REVISION.InitializedOffsetKeys.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:14940:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScannerXMm` · L259–259

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L259-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerXMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScannerXMm` · L259–259

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L259-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerXMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScannerXMm` · L259–259

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L259-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerXMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ScannerYMm` · L260–260

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L260-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerYMm |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ScannerYMm` · L260–260

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L260-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerYMm.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ScannerYMm` · L260–260

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L260-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ScannerYMm.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### DelegateDeclaration `ManualInspectionFieldEvaluator` · L262–263

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:262–263](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L262-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ManualInspectionFieldEvaluator |
| 접근/수식자 | Public / public |
| 반환/값 타입 | 타입 정보 없음 |
| 소속 타입 | (최상위) |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| finalDesignOffsetUm | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| limits | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1079–1079](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1079-L1079) | _fieldEvaluator | True |
| [Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs:1758–1758](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionWorkspace.cs#L1758-L1758) | _fieldEvaluator | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OperatorResult` · L274–275

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:274–275](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L274-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_WORKING_STATE.OperatorResult |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16945:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OperatorResult` · L275–275

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L275-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? Drilling.Common.Review.ManualInspection.ST_MANUAL_WORKING_STATE.OperatorResult.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16945:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OperatorResult` · L275–275

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L275-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_WORKING_STATE.OperatorResult.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:16945:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_OPERATOR_RESULT? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetEditPreviousCandidate` · L294–295

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:294–295](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L294-L295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE? Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetEditPreviousCandidate |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetEditPreviousCandidate` · L295–295

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L295-L295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE? Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetEditPreviousCandidate.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE? |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetEditPreviousCandidate` · L295–295

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:295–295](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L295-L295)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetEditPreviousCandidate.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `History` · L296–296

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L296-L296)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.History |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 296 | Array.Empty<ST_MANUAL_HISTORY> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY[] System.Array.Empty<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<ST_MANUAL_HISTORY>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_History` · L296–296

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L296-L296)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.History.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_History` · L296–296

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L296-L296)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.History.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_HISTORY> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CandidateBackups` · L297–297

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L297-L297)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.CandidateBackups |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 297 | Array.Empty<ST_MANUAL_CANDIDATE> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE[] System.Array.Empty<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<ST_MANUAL_CANDIDATE>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CandidateBackups` · L297–297

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L297-L297)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.CandidateBackups.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CandidateBackups` · L297–297

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:297–297](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L297-L297)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.CandidateBackups.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ConsumedMeasurementHistory` · L298–298

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L298-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.ConsumedMeasurementHistory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 298 | Array.Empty<ST_MANUAL_CONSUMED_MEASUREMENT> | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT[] System.Array.Empty<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<ST_MANUAL_CONSUMED_MEASUREMENT>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ConsumedMeasurementHistory` · L298–298

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L298-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.ConsumedMeasurementHistory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ConsumedMeasurementHistory` · L298–298

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L298-L298)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.ConsumedMeasurementHistory.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CONSUMED_MEASUREMENT> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetTimelineRevisionIds` · L300–300

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L300-L300)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetTimelineRevisionIds |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>Up to eleven correction states: the current state and at most ten previous applies.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetTimelineRevisionIds` · L300–300

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L300-L300)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetTimelineRevisionIds.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetTimelineRevisionIds` · L300–300

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:300–300](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L300-L300)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetTimelineRevisionIds.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<string> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OffsetHistoryCursor` · L302–302

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L302-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetHistoryCursor |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

원본 XML 주석:

````xml
/// <summary>-1 with an empty timeline denotes an older session, restored as a current-only baseline.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OffsetHistoryCursor` · L302–302

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L302-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetHistoryCursor.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_OffsetHistoryCursor` · L302–302

[Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:302–302](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs#L302-L302)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION.OffsetHistoryCursor.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:17744:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
