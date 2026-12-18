# Drilling.Common/Interface/CPowerMeasureEvidence.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | 5d6f5542ef6b1b74f29d456f3641655cef8a27eec5f16738172230d4404fb8ee |
| 파일 분류 | code |
| 원본 크기/행 | 8,650 bytes / 152 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../diagrams/files/337068901438a5383a3b.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| ST_POWER_MEASURE_REFERENCE | RecordDeclaration | 7–7 | ST_POWER_MEASURE_REFERENCE |
| ST_POWER_CORRECTION_DECISION | RecordDeclaration | 10–20 | ST_POWER_CORRECTION_DECISION |
| ST_POWER_MEASURE_TRACE | RecordDeclaration | 23–33 | ST_POWER_MEASURE_TRACE |
| CPowerMeasureEvidence | ClassDeclaration | 36–96 | CPowerMeasureEvidence |
| CPowerMeasureEvidenceWriter | ClassDeclaration | 102–152 | CPowerMeasureEvidenceWriter |
| Delivery | RecordDeclaration | 104–104 | Delivery |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| RequestedDeltaAngle | PropertyDeclaration | L15–15 | double Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.RequestedDeltaAngle |
| WasClamped | PropertyDeclaration | L16–16 | bool Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.WasClamped |
| SlopeRole | PropertyDeclaration | L17–18 | string Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRole |
| SlopeRoleOverride | PropertyDeclaration | L19–19 | string? Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRoleOverride |
| get_SlopeRoleOverride | GetAccessorDeclaration | L19–19 | string? Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRoleOverride.get |
| set_SlopeRoleOverride | InitAccessorDeclaration | L19–19 | void Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRoleOverride.init |
| RequestedAngle | PropertyDeclaration | L27–27 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.RequestedAngle |
| get_RequestedAngle | GetAccessorDeclaration | L27–27 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.RequestedAngle.get |
| set_RequestedAngle | InitAccessorDeclaration | L27–27 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.RequestedAngle.init |
| ActualAngle | PropertyDeclaration | L28–28 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ActualAngle |
| get_ActualAngle | GetAccessorDeclaration | L28–28 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ActualAngle.get |
| set_ActualAngle | InitAccessorDeclaration | L28–28 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ActualAngle.init |
| Measurement | PropertyDeclaration | L29–29 | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Measurement |
| get_Measurement | GetAccessorDeclaration | L29–29 | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Measurement.get |
| set_Measurement | InitAccessorDeclaration | L29–29 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Measurement.init |
| Decision | PropertyDeclaration | L30–30 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Decision |
| get_Decision | GetAccessorDeclaration | L30–30 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Decision.get |
| set_Decision | InitAccessorDeclaration | L30–30 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Decision.init |
| Start | PropertyDeclaration | L31–31 | Drilling.Common.Interface.ST_POWER_MEASURE_START? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Start |
| get_Start | GetAccessorDeclaration | L31–31 | Drilling.Common.Interface.ST_POWER_MEASURE_START? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Start.get |
| set_Start | InitAccessorDeclaration | L31–31 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Start.init |
| ReferenceAngleBasis | PropertyDeclaration | L32–32 | string Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ReferenceAngleBasis |
| get_ReferenceAngleBasis | GetAccessorDeclaration | L32–32 | string Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ReferenceAngleBasis.get |
| set_ReferenceAngleBasis | InitAccessorDeclaration | L32–32 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ReferenceAngleBasis.init |
| SchemaVersion | FieldDeclaration | L38–38 | string Drilling.Common.Interface.CPowerMeasureEvidence.SchemaVersion |
| FieldNames | PropertyDeclaration | L39–45 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldNames |
| get_FieldNames | GetAccessorDeclaration | L39–39 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldNames.get |
| Slope | MethodDeclaration | L47–52 | double? Drilling.Common.Interface.CPowerMeasureEvidence.Slope(Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?) |
| CsvHeaders | PropertyDeclaration | L55–55 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.CsvHeaders |
| CsvValues | MethodDeclaration | L56–57 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.CsvValues(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) |
| FieldValues | MethodDeclaration | L59–84 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldValues(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) |
| Format | MethodDeclaration | L86–93 | string Drilling.Common.Interface.CPowerMeasureEvidence.Format(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) |
| Number | MethodDeclaration | L95–95 | string Drilling.Common.Interface.CPowerMeasureEvidence.Number(double) |
| _queue | FieldDeclaration | L105–105 | System.Threading.Channels.Channel<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery> Drilling.Common.Interface.CPowerMeasureEvidenceWriter._queue |
| _stateSink | FieldDeclaration | L106–106 | System.Action<string, string>? Drilling.Common.Interface.CPowerMeasureEvidenceWriter._stateSink |
| _completion | FieldDeclaration | L107–107 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureEvidenceWriter._completion |
| _dropped | FieldDeclaration | L108–108 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter._dropped |
| _sinkFailures | FieldDeclaration | L108–108 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter._sinkFailures |
| DroppedCount | PropertyDeclaration | L109–109 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DroppedCount |
| SinkFailureCount | PropertyDeclaration | L110–110 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter.SinkFailureCount |
| DrainTimedOut | PropertyDeclaration | L111–111 | bool Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DrainTimedOut |
| get_DrainTimedOut | GetAccessorDeclaration | L111–111 | bool Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DrainTimedOut.get |
| set_DrainTimedOut | SetAccessorDeclaration | L111–111 | void Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DrainTimedOut.set |
| .ctor | ConstructorDeclaration | L113–132 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter.CPowerMeasureEvidenceWriter(System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>, int, System.Action<string, string>?) |
| Enqueue | MethodDeclaration | L134–137 | void Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Enqueue(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |
| EnqueueState | MethodDeclaration | L139–142 | void Drilling.Common.Interface.CPowerMeasureEvidenceWriter.EnqueueState(string, string) |
| CompleteAsync | MethodDeclaration | L145–151 | System.Threading.Tasks.Task<bool> Drilling.Common.Interface.CPowerMeasureEvidenceWriter.CompleteAsync(System.TimeSpan) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `RequestedDeltaAngle` · L15–15

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.RequestedDeltaAngle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:443:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `WasClamped` · L16–16

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.WasClamped |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:443:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SlopeRole` · L17–18

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:17–18](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L17-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRole |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:443:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | conditional-expression | 조건에 따라 결과식을 선택합니다: !SlopeWPerDegree.HasValue ? "UNAVAILABLE" : SlopeRoleOverride ?? (Method is "BRACKET" or "SECANT" ? "ANGLE_ESTIMATE" : "OBSERVATION_ONLY") |
| 18 | conditional-expression | 조건에 따라 결과식을 선택합니다: Method is "BRACKET" or "SECANT" ? "ANGLE_ESTIMATE" : "OBSERVATION_ONLY" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SlopeRoleOverride` · L19–19

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRoleOverride |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:443:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SlopeRoleOverride` · L19–19

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRoleOverride.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:443:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SlopeRoleOverride` · L19–19

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.SlopeRoleOverride.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:443:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RequestedAngle` · L27–27

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.RequestedAngle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RequestedAngle` · L27–27

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.RequestedAngle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RequestedAngle` · L27–27

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.RequestedAngle.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ActualAngle` · L28–28

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ActualAngle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ActualAngle` · L28–28

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ActualAngle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ActualAngle` · L28–28

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ActualAngle.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Measurement` · L29–29

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Measurement |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Measurement` · L29–29

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Measurement.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Measurement` · L29–29

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Measurement.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Decision` · L30–30

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Decision |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Decision` · L30–30

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Decision.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Decision` · L30–30

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Decision.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Start` · L31–31

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_START? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Start |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_START? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Start` · L31–31

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_START? Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Start.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_START? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Start` · L31–31

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.Start.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Interface.ST_POWER_MEASURE_START? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ReferenceAngleBasis` · L32–32

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ReferenceAngleBasis |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ReferenceAngleBasis` · L32–32

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ReferenceAngleBasis.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ReferenceAngleBasis` · L32–32

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ReferenceAngleBasis.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1214:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `SchemaVersion` · L38–38

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:38–38](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L38-L38)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureEvidence.SchemaVersion |
| 접근/수식자 | Public / public, const |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: SchemaVersion = "12.11.0" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FieldNames` · L39–45

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:39–45](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L39-L45)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldNames |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 39 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<string> System.Array.AsReadOnly<string>(string[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(new[] { "SchemaVersion", "RunId", "Sequence", "TimestampUtc", "Elapsed_ms", "Recipe", "Origin", "Head", "Sensor", "Simulation", "Event", "Attempt", "Target_W", "Tolerance_W", "Requested_ATT_deg", "Actual… |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FieldNames` · L39–39

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L39-L39)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldNames.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Slope` · L47–52

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:47–52](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L47-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.CPowerMeasureEvidence.Slope(Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| first | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE | None | False /  |
| second | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L279-L279) | CPowerMeasureEvidence.Slope | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L427-L427) | CPowerMeasureEvidence.Slope | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L47-L47) | CPowerMeasureEvidence.Slope | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L60-L60) | CPowerMeasureEvidence.Slope | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 51 | double.IsFinite | resolved | bool double.IsFinite(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 49 | if | 조건에 따라 분기합니다: if (second is null &#124;&#124; second.Angle == first.Angle) |
| 49 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 50 | local-declaration | 지역 변수를 선언합니다: var value = (second.Power - first.Power) / (second.Angle - first.Angle); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: value = (second.Power - first.Power) / (second.Angle - first.Angle) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 51 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.IsFinite(value) ? value : null |
| 51 | return | 호출자에게 값 또는 제어를 반환합니다: return double.IsFinite(value) ? value : null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Slope"]
 N0["L49 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CsvHeaders` · L55–55

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L55-L55)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.CsvHeaders |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CsvValues` · L56–57

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:56–57](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L56-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.CsvValues(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| trace | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE | None | False /  |
| recipeId | string | None | False /  |
| simulation | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 57 | FieldValues | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldValues(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:59 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FieldValues(trace, recipeId, simulation) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FieldValues` · L59–84

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:59–84](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L59-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldValues(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| trace | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE | None | False /  |
| recipeId | string | None | False /  |
| simulation | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureEvidence.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L57-L57) | FieldValues | False |
| [Drilling.Common/Interface/CPowerMeasureEvidence.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L88-L88) | FieldValues | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 66 | trace.AtUtc.ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 69 | string.Join | resolved | string string.Join<string>(char, System.Collections.Generic.IEnumerable<string>) |
| 69 | measured.Readings.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 75 | .ToString | resolved | string System.DateTimeOffset.ToString(string?, System.IFormatProvider?) |
| 79 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<string> System.Array.AsReadOnly<string>(string[]) |
| 79 | fields.Select(value => value switch { null => "", double number => Number(number), bool flag => flag ? "true" : "false", _ => Convert.ToString(value, CultureInfo.InvariantCulture) ?? "" }).ToArray | resolved | string[] System.Collections.Generic.IEnumerable<string>.ToArray<string>() |
| 79 | fields.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<object?>.Select<object?, string>(System.Func<object?, string>) |
| 81 | Number | resolved | string Drilling.Common.Interface.CPowerMeasureEvidence.Number(double) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:95 |
| 82 | Convert.ToString | resolved | string? System.Convert.ToString(object?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 61 | local-declaration | 지역 변수를 선언합니다: var decision = trace.Decision; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: decision = trace.Decision |
| 62 | local-declaration | 지역 변수를 선언합니다: var first = decision?.Reference1 ?? trace.Start?.Reference1; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: first = decision?.Reference1 ?? trace.Start?.Reference1 |
| 63 | local-declaration | 지역 변수를 선언합니다: var second = decision?.Reference2 ?? trace.Start?.Reference2; |
| 63 | variable-initializer | 변수의 초기값을 지정합니다: second = decision?.Reference2 ?? trace.Start?.Reference2 |
| 64 | local-declaration | 지역 변수를 선언합니다: object?[] fields = [ SchemaVersion, trace.RunId, trace.Sequence, trace.AtUtc.ToString("O", CultureInfo.InvariantCulture), trace.ElapsedMs, recipeId, trace.Origin, trace.HeadNo, trace.PowerMeterNo, simulation, trace.Event, trace.At |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: fields = [ SchemaVersion, trace.RunId, trace.Sequence, trace.AtUtc.ToString("O", CultureInfo.InvariantCulture), trace.ElapsedMs, recipeId, trace.Origin, trace.HeadNo, trace.PowerMeterNo, simulation, trace.Event, trace.Attempt, tra |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: trace.AtUtc.ToString("O", CultureInfo.InvariantCulture) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join('&#124;', measured.Readings.Select(Number)) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured.Readings.Select(Number) |
| 69 | conditional-expression | 조건에 따라 결과식을 선택합니다: trace.Measurement is { } measured ? string.Join('&#124;', measured.Readings.Select(Number)) : null |
| 71 | conditional-expression | 조건에 따라 결과식을 선택합니다: first is not null && second is not null ? second.Angle - first.Angle : null |
| 72 | conditional-expression | 조건에 따라 결과식을 선택합니다: first is not null && second is not null ? second.Power - first.Power : null |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString("O", CultureInfo.InvariantCulture) |
| 76 | conditional-expression | 조건에 따라 결과식을 선택합니다: trace.Start is { } start ? start.SlopeWPerDegree.HasValue ? "TABLE_INTERPOLATION" : "UNAVAILABLE" : null |
| 76 | conditional-expression | 조건에 따라 결과식을 선택합니다: start.SlopeWPerDegree.HasValue ? "TABLE_INTERPOLATION" : "UNAVAILABLE" |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(fields.Select(value => value switch { null => "", double number => Number(number), bool flag => flag ? "true" : "false", _ => Convert.ToString(value, CultureInfo.InvariantCulture) ?? "" }).ToArray()) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Select(value => value switch { null => "", double number => Number(number), bool flag => flag ? "true" : "false", _ => Convert.ToString(value, CultureInfo.InvariantCulture) ?? "" }).ToArray() |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fields.Select(value => value switch { null => "", double number => Number(number), bool flag => flag ? "true" : "false", _ => Convert.ToString(value, CultureInfo.InvariantCulture) ?? "" }) |
| 79 | return | 호출자에게 값 또는 제어를 반환합니다: return Array.AsReadOnly(fields.Select(value => value switch { null => "", double number => Number(number), bool flag => flag ? "true" : "false", _ => Convert.ToString(value, CultureInfo.InvariantCulture) ?? "" }).ToArray()); |
| 79 | switch-expression | 값별 결과식을 선택합니다: value switch { null => "", double number => Number(number), bool flag => flag ? "true" : "false", _ => Convert.ToString(value, CultureInfo.InvariantCulture) ?? "" } |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(number) |
| 81 | conditional-expression | 조건에 따라 결과식을 선택합니다: flag ? "true" : "false" |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToString(value, CultureInfo.InvariantCulture) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FieldValues"]
 N0["L79 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Format` · L86–93

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:86–93](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L86-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureEvidence.Format(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| trace | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE | None | False /  |
| recipeId | string | None | False /  |
| simulation | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L247-L247) | CPowerMeasureEvidence.Format | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 88 | FieldValues | resolved | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Interface.CPowerMeasureEvidence.FieldValues(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:59 |
| 90 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 90 | FieldNames.Select((name, index) => (name, value: values[index])) .Where(pair => pair.name != "Readings_W" && pair.value.Length > 0) .Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<(string name, string value)>.Select<(string name, string value), string>(System.Func<(string name, string value), string>) |
| 90 | FieldNames.Select((name, index) => (name, value: values[index])) .Where | resolved | System.Collections.Generic.IEnumerable<(string name, string value)> System.Collections.Generic.IEnumerable<(string name, string value)>.Where<(string name, string value)>(System.Func<(string name, string value), bool>) |
| 90 | FieldNames.Select | resolved | System.Collections.Generic.IEnumerable<(string name, string value)> System.Collections.Generic.IEnumerable<string>.Select<string, (string name, string value)>(System.Func<string, int, (string name, string value)>) |
| 92 | pair.value.Replace("\r", "\\r").Replace | resolved | string string.Replace(string, string?) |
| 92 | pair.value.Replace | resolved | string string.Replace(string, string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FieldValues(trace, recipeId, simulation) |
| 88 | local-declaration | 지역 변수를 선언합니다: var values = FieldValues(trace, recipeId, simulation); |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: values = FieldValues(trace, recipeId, simulation) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FieldNames.Select((name, index) => (name, value: values[index])) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FieldNames.Select((name, index) => (name, value: values[index])) .Where(pair => pair.name != "Readings_W" && pair.value.Length > 0) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("; ", FieldNames.Select((name, index) => (name, value: values[index])) .Where(pair => pair.name != "Readings_W" && pair.value.Length > 0) .Select(pair => pair.name + "=" + pair.value.Replace("\r", "\\r").Repl… |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FieldNames.Select((name, index) => (name, value: values[index])) .Where(pair => pair.name != "Readings_W" && pair.value.Length > 0) .Select(pair => pair.name + "=" + pair.value.Replace("\r", "\\r").Replace("\n", "\\n")) |
| 90 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join("; ", FieldNames.Select((name, index) => (name, value: values[index])) .Where(pair => pair.name != "Readings_W" && pair.value.Length > 0) .Select(pair => pair.name + "=" + pair.value.Replace("\r", "\\r").Replace |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.value.Replace("\r", "\\r").Replace("\n", "\\n") |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pair.value.Replace("\r", "\\r") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L95–95

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:95–95](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L95-L95)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureEvidence.Number(double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:1956:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureEvidence.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L81-L81) | Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 95 | value.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.ToString("R", CultureInfo.InvariantCulture) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_queue` · L105–105

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Channels.Channel<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery> Drilling.Common.Interface.CPowerMeasureEvidenceWriter._queue |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.Channels.Channel<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stateSink` · L106–106

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string, string>? Drilling.Common.Interface.CPowerMeasureEvidenceWriter._stateSink |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Action<string, string>? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_completion` · L107–107

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L107-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureEvidenceWriter._completion |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_dropped` · L108–108

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter._dropped |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sinkFailures` · L108–108

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L108-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter._sinkFailures |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DroppedCount` · L109–109

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L109-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DroppedCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 109 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _dropped) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SinkFailureCount` · L110–110

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L110-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureEvidenceWriter.SinkFailureCount |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | Volatile.Read | resolved | int System.Threading.Volatile.Read(ref readonly int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Volatile.Read(ref _sinkFailures) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `DrainTimedOut` · L111–111

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DrainTimedOut |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_DrainTimedOut` · L111–111

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DrainTimedOut.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_DrainTimedOut` · L111–111

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureEvidenceWriter.DrainTimedOut.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L113–132

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:113–132](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L113-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter.CPowerMeasureEvidenceWriter(System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>, int, System.Action<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sink | System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> | None | False /  |
| capacity | int | None | True / 256 |
| stateSink | System.Action<string, string>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L27-L27) | new | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 115 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 116 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 116 | nameof | unresolved | None |
| 118 | Channel.CreateBounded<Delivery> | resolved | System.Threading.Channels.Channel<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery> System.Threading.Channels.Channel.CreateBounded<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery>(System.Threading.Channels.BoundedChannelOptions) |
| 118 | new BoundedChannelOptions | resolved | System.Threading.Channels.BoundedChannelOptions.BoundedChannelOptions(int) |
| 120 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 122 | _queue.Reader.ReadAllAsync().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredCancelableAsyncEnumerable<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery> System.Collections.Generic.IAsyncEnumerable<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery>.ConfigureAwait<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery>(bool) |
| 122 | _queue.Reader.ReadAllAsync | resolved · 동적 구현 선택 가능 | System.Collections.Generic.IAsyncEnumerable<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery> System.Threading.Channels.ChannelReader<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery>.ReadAllAsync(System.Threading.CancellationToken) |
| 126 | sink | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.Invoke(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |
| 127 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<string, string>.Invoke(string, string) |
| 129 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(sink) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(capacity)) |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(capacity) |
| 116 | if | 조건에 따라 분기합니다: if (capacity < 1) |
| 116 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(capacity)); |
| 117 | assignment | 값을 대상에 대입합니다: _stateSink = stateSink |
| 118 | assignment | 값을 대상에 대입합니다: _queue = Channel.CreateBounded<Delivery>(new BoundedChannelOptions(capacity) { SingleReader = true, SingleWriter = false, FullMode = BoundedChannelFullMode.Wait }) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Channel.CreateBounded<Delivery>(new BoundedChannelOptions(capacity) { SingleReader = true, SingleWriter = false, FullMode = BoundedChannelFullMode.Wait }) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new BoundedChannelOptions(capacity) { SingleReader = true, SingleWriter = false, FullMode = BoundedChannelFullMode.Wait } |
| 119 | assignment | 값을 대상에 대입합니다: SingleReader = true |
| 119 | assignment | 값을 대상에 대입합니다: SingleWriter = false |
| 119 | assignment | 값을 대상에 대입합니다: FullMode = BoundedChannelFullMode.Wait |
| 120 | assignment | 값을 대상에 대입합니다: _completion = Task.Run(async () => { await foreach (var entry in _queue.Reader.ReadAllAsync().ConfigureAwait(false)) { try { if (entry.Trace is { } trace) sink(trace); else _stateSink?.Invoke(entry.State!, entry.Message!); } catch |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { await foreach (var entry in _queue.Reader.ReadAllAsync().ConfigureAwait(false)) { try { if (entry.Trace is { } trace) sink(trace); else _stateSink?.Invoke(entry.State!, entry.Message!); } catch { I… |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _queue.Reader.ReadAllAsync().ConfigureAwait(false) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _queue.Reader.ReadAllAsync() |
| 122 | foreach | 컬렉션 요소를 순회합니다: foreach (var entry in _queue.Reader.ReadAllAsync().ConfigureAwait(false)) |
| 124 | try | 예외 처리 범위입니다: try |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: sink(trace) |
| 126 | if | 조건에 따라 분기합니다: if (entry.Trace is { } trace) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(entry.State!, entry.Message!) |
| 127 | else | 앞 조건이 거짓인 경로입니다: else |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _sinkFailures) |
| 129 | catch | 지정 예외를 처리합니다: catch  |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L116 if"]
 M -->|포함| N0
 N1["L122 foreach"]
 M -->|포함| N1
 N2["L124 try"]
 N1 -->|포함| N2
 N3["L126 if"]
 N2 -->|포함| N3
 N4["L127 else"]
 N3 -->|포함| N4
 N5["L129 catch"]
 N2 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Enqueue` · L134–137

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:134–137](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L134-L137)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Enqueue(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| entry | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 136 | _queue.Writer.TryWrite | resolved | bool System.Threading.Channels.ChannelWriter<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery>.TryWrite(Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery) |
| 136 | new | resolved | Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery.Delivery(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE?, string?, string?) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:104 |
| 136 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _queue.Writer.TryWrite(new(entry)) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(entry) |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _dropped) |
| 136 | if | 조건에 따라 분기합니다: if (!_queue.Writer.TryWrite(new(entry))) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Enqueue"]
 N0["L136 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnqueueState` · L139–142

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:139–142](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L139-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureEvidenceWriter.EnqueueState(string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | string | None | False /  |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L238-L238) | EvidenceWriter.EnqueueState | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 141 | _queue.Writer.TryWrite | resolved | bool System.Threading.Channels.ChannelWriter<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery>.TryWrite(Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery) |
| 141 | new | resolved | Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery.Delivery(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE?, string?, string?) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:104 |
| 141 | Interlocked.Increment | resolved | int System.Threading.Interlocked.Increment(ref int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _queue.Writer.TryWrite(new(null, state, message)) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, state, message) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _dropped) |
| 141 | if | 조건에 따라 분기합니다: if (!_queue.Writer.TryWrite(new(null, state, message))) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnqueueState"]
 N0["L141 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CompleteAsync` · L145–151

[Drilling.Common/Interface/CPowerMeasureEvidence.cs:145–151](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureEvidence.cs#L145-L151)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.Common.Interface.CPowerMeasureEvidenceWriter.CompleteAsync(System.TimeSpan) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureEvidence.cs:6269:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Called after device cleanup. A stalled sink may continue in the background after the bounded wait.</summary>
````

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| timeout | System.TimeSpan | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:192–192](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L192-L192) | _evidenceWriter.CompleteAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 147 | new ArgumentOutOfRangeException | resolved | System.ArgumentOutOfRangeException.ArgumentOutOfRangeException(string?) |
| 147 | nameof | unresolved | None |
| 148 | _queue.Writer.TryComplete | resolved · 동적 구현 선택 가능 | bool System.Threading.Channels.ChannelWriter<Drilling.Common.Interface.CPowerMeasureEvidenceWriter.Delivery>.TryComplete(System.Exception?) |
| 149 | _completion.WaitAsync(timeout).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 149 | _completion.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WaitAsync(System.TimeSpan) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentOutOfRangeException(nameof(timeout)) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(timeout) |
| 147 | if | 조건에 따라 분기합니다: if (timeout <= TimeSpan.Zero &#124;&#124; timeout == Timeout.InfiniteTimeSpan) |
| 147 | throw | 예외를 발생/전달합니다: throw new ArgumentOutOfRangeException(nameof(timeout)); |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _queue.Writer.TryComplete() |
| 149 | await | 비동기 완료를 기다립니다: await _completion.WaitAsync(timeout).ConfigureAwait(false) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _completion.WaitAsync(timeout).ConfigureAwait(false) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _completion.WaitAsync(timeout) |
| 149 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 149 | try | 예외 처리 범위입니다: try |
| 150 | assignment | 값을 대상에 대입합니다: DrainTimedOut = true |
| 150 | catch | 지정 예외를 처리합니다: catch (TimeoutException) |
| 150 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CompleteAsync"]
 N0["L147 if"]
 M -->|포함| N0
 N1["L149 try"]
 M -->|포함| N1
 N2["L150 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Interface/CPowerMeasureEvidence.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
