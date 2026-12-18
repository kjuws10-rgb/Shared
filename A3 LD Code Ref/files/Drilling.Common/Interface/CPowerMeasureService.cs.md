# Drilling.Common/Interface/CPowerMeasureService.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 543678f2c0c5632cfffefca3a42214eb50f93a8c |
| 원본 SHA256 | e5ea1fbebc451ec52e30298dfc55ee881b0a5d9950d6bced7b5c3e2b2c89df93 |
| 파일 분류 | code |
| 원본 크기/행 | 25,321 bytes / 435 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../diagrams/files/2b9c399e9a1bcb38dbae.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CPowerMeasureService | ClassDeclaration | 4–336 | CPowerMeasureService: IAsyncDisposable |
| TraceContext | ClassDeclaration | 320–329 | TraceContext |
| ST_POWER_MEASURE_TARGET | RecordDeclaration | 338–338 | ST_POWER_MEASURE_TARGET |
| ST_POWER_MEASURE_OPTIONS | RecordDeclaration | 339–356 | ST_POWER_MEASURE_OPTIONS |
| ST_POWER_MEASURE_SAMPLE | RecordDeclaration | 358–364 | ST_POWER_MEASURE_SAMPLE |
| ST_POWER_MEASURE_HEAD | RecordDeclaration | 365–371 | ST_POWER_MEASURE_HEAD |
| ST_POWER_MEASURE_SNAPSHOT | RecordDeclaration | 373–377 | ST_POWER_MEASURE_SNAPSHOT |
| IPowerMeasureSession | InterfaceDeclaration | 379–390 | IPowerMeasureSession |
| CPowerMeasureSimulationSession | ClassDeclaration | 393–419 | CPowerMeasureSimulationSession: IPowerMeasureSession |
| ST_POWER_MEASURE_START | RecordDeclaration | 421–428 | ST_POWER_MEASURE_START |
| IPowerMeasureTable | InterfaceDeclaration | 430–434 | IPowerMeasureTable |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _sync | FieldDeclaration | L6–6 | object Drilling.Common.Interface.CPowerMeasureService._sync |
| _heads | FieldDeclaration | L7–7 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD> Drilling.Common.Interface.CPowerMeasureService._heads |
| _cancellation | FieldDeclaration | L8–8 | System.Threading.CancellationTokenSource? Drilling.Common.Interface.CPowerMeasureService._cancellation |
| _completion | FieldDeclaration | L9–9 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService._completion |
| _stageState | FieldDeclaration | L10–10 | string Drilling.Common.Interface.CPowerMeasureService._stageState |
| _origin | FieldDeclaration | L11–11 | string Drilling.Common.Interface.CPowerMeasureService._origin |
| _runId | FieldDeclaration | L12–12 | string Drilling.Common.Interface.CPowerMeasureService._runId |
| GetSnapshot | MethodDeclaration | L13–17 | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT Drilling.Common.Interface.CPowerMeasureService.GetSnapshot() |
| ValidateTargets | MethodDeclaration | L19–30 | void Drilling.Common.Interface.CPowerMeasureService.ValidateTargets(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>) |
| Start | MethodDeclaration | L32–33 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Start(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, string) |
| Start | MethodDeclaration | L35–54 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Start(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, string, System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>?, string?) |
| Stop | MethodDeclaration | L56–63 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Stop() |
| DisposeAsync | MethodDeclaration | L65–65 | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureService.DisposeAsync() |
| RunBatch | MethodDeclaration | L66–109 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.RunBatch(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET[], Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationTokenSource, Drilling.Common.Interface.CPowerMeasureService.TraceContext) |
| RunHead | MethodDeclaration | L111–270 | System.Threading.Tasks.Task<bool> Drilling.Common.Interface.CPowerMeasureService.RunHead(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, Drilling.Common.Interface.CPowerMeasureService.TraceContext) |
| State | LocalFunctionStatement | L256–260 | void State(string, string) |
| Emit | LocalFunctionStatement | L261–269 | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) |
| NextDecision | MethodDeclaration | L272–318 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Drilling.Common.Interface.CPowerMeasureService.NextDecision(System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>, double) |
| Reference | LocalFunctionStatement | L275–275 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE) |
| Decision | LocalFunctionStatement | L276–280 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Decision(string, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, double, double, double?, string) |
| _started | FieldDeclaration | L322–322 | long Drilling.Common.Interface.CPowerMeasureService.TraceContext._started |
| _sequence | FieldDeclaration | L323–323 | long Drilling.Common.Interface.CPowerMeasureService.TraceContext._sequence |
| Sink | PropertyDeclaration | L324–324 | System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>? Drilling.Common.Interface.CPowerMeasureService.TraceContext.Sink |
| Create | MethodDeclaration | L325–328 | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE Drilling.Common.Interface.CPowerMeasureService.TraceContext.Create(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int, string, string) |
| Update | MethodDeclaration | L331–335 | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) |
| ToleranceW | PropertyDeclaration | L341–341 | double? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ToleranceW |
| get_ToleranceW | GetAccessorDeclaration | L341–341 | double? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ToleranceW.get |
| set_ToleranceW | InitAccessorDeclaration | L341–341 | void Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ToleranceW.init |
| MaximumAttempts | PropertyDeclaration | L342–342 | int? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaximumAttempts |
| get_MaximumAttempts | GetAccessorDeclaration | L342–342 | int? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaximumAttempts.get |
| set_MaximumAttempts | InitAccessorDeclaration | L342–342 | void Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaximumAttempts.init |
| CoolingTimeMs | PropertyDeclaration | L343–343 | int Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.CoolingTimeMs |
| get_CoolingTimeMs | GetAccessorDeclaration | L343–343 | int Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.CoolingTimeMs.get |
| set_CoolingTimeMs | InitAccessorDeclaration | L343–343 | void Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.CoolingTimeMs.init |
| Tolerance | PropertyDeclaration | L344–349 | double Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.Tolerance |
| MaxAttempts | PropertyDeclaration | L350–355 | int Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaxAttempts |
| Readings | PropertyDeclaration | L360–360 | System.Collections.Generic.IReadOnlyList<double> Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.Readings |
| get_Readings | GetAccessorDeclaration | L360–360 | System.Collections.Generic.IReadOnlyList<double> Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.Readings.get |
| set_Readings | InitAccessorDeclaration | L360–360 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.Readings.init |
| MeasuredAtUtc | PropertyDeclaration | L361–361 | System.DateTimeOffset? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MeasuredAtUtc |
| get_MeasuredAtUtc | GetAccessorDeclaration | L361–361 | System.DateTimeOffset? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MeasuredAtUtc.get |
| set_MeasuredAtUtc | InitAccessorDeclaration | L361–361 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MeasuredAtUtc.init |
| RequestedAngle | PropertyDeclaration | L362–362 | double? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.RequestedAngle |
| get_RequestedAngle | GetAccessorDeclaration | L362–362 | double? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.RequestedAngle.get |
| set_RequestedAngle | InitAccessorDeclaration | L362–362 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.RequestedAngle.init |
| MoveRequested | PropertyDeclaration | L363–363 | bool Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MoveRequested |
| get_MoveRequested | GetAccessorDeclaration | L363–363 | bool Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MoveRequested.get |
| set_MoveRequested | InitAccessorDeclaration | L363–363 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MoveRequested.init |
| InitialAngle | PropertyDeclaration | L367–367 | double? Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.InitialAngle |
| get_InitialAngle | GetAccessorDeclaration | L367–367 | double? Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.InitialAngle.get |
| set_InitialAngle | InitAccessorDeclaration | L367–367 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.InitialAngle.init |
| StartDetail | PropertyDeclaration | L368–368 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.StartDetail |
| get_StartDetail | GetAccessorDeclaration | L368–368 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.StartDetail.get |
| set_StartDetail | InitAccessorDeclaration | L368–368 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.StartDetail.init |
| TableState | PropertyDeclaration | L369–369 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.TableState |
| get_TableState | GetAccessorDeclaration | L369–369 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.TableState.get |
| set_TableState | InitAccessorDeclaration | L369–369 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.TableState.init |
| Trace | PropertyDeclaration | L370–370 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.Trace |
| get_Trace | GetAccessorDeclaration | L370–370 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.Trace.get |
| set_Trace | InitAccessorDeclaration | L370–370 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.Trace.init |
| Origin | PropertyDeclaration | L375–375 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.Origin |
| get_Origin | GetAccessorDeclaration | L375–375 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.Origin.get |
| set_Origin | InitAccessorDeclaration | L375–375 | void Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.Origin.init |
| RunId | PropertyDeclaration | L376–376 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.RunId |
| get_RunId | GetAccessorDeclaration | L376–376 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.RunId.get |
| set_RunId | InitAccessorDeclaration | L376–376 | void Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.RunId.init |
| CheckStageReady | MethodDeclaration | L381–381 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.CheckStageReady(System.Threading.CancellationToken) |
| Prepare | MethodDeclaration | L382–382 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.Prepare(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| GetAttenuatorPosition | MethodDeclaration | L384–384 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.IPowerMeasureSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| MoveAttenuator | MethodDeclaration | L385–385 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.MoveAttenuator(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, double, System.Threading.CancellationToken) |
| BeginMeasurement | MethodDeclaration | L386–386 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.BeginMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| EndMeasurement | MethodDeclaration | L387–387 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| ReadPower | MethodDeclaration | L388–388 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.IPowerMeasureSession.ReadPower(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| Finish | MethodDeclaration | L389–389 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.Finish(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| _angles | FieldDeclaration | L395–395 | System.Collections.Concurrent.ConcurrentDictionary<int, double> Drilling.Common.Interface.CPowerMeasureSimulationSession._angles |
| CheckStageReady | MethodDeclaration | L396–396 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.CheckStageReady(System.Threading.CancellationToken) |
| BeginMeasurement | MethodDeclaration | L397–397 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.BeginMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| EndMeasurement | MethodDeclaration | L398–398 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| Prepare | MethodDeclaration | L399–399 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.Prepare(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| GetAttenuatorPosition | MethodDeclaration | L400–404 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureSimulationSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| MoveAttenuator | MethodDeclaration | L406–410 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.MoveAttenuator(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, double, System.Threading.CancellationToken) |
| ReadPower | MethodDeclaration | L412–416 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureSimulationSession.ReadPower(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| Finish | MethodDeclaration | L418–418 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.Finish(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| Kind | PropertyDeclaration | L423–423 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.Kind |
| get_Kind | GetAccessorDeclaration | L423–423 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.Kind.get |
| set_Kind | InitAccessorDeclaration | L423–423 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.Kind.init |
| SourcePath | PropertyDeclaration | L424–424 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.SourcePath |
| get_SourcePath | GetAccessorDeclaration | L424–424 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.SourcePath.get |
| set_SourcePath | InitAccessorDeclaration | L424–424 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.SourcePath.init |
| Reference1 | PropertyDeclaration | L425–425 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference1 |
| get_Reference1 | GetAccessorDeclaration | L425–425 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference1.get |
| set_Reference1 | InitAccessorDeclaration | L425–425 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference1.init |
| Reference2 | PropertyDeclaration | L426–426 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference2 |
| get_Reference2 | GetAccessorDeclaration | L426–426 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference2.get |
| set_Reference2 | InitAccessorDeclaration | L426–426 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference2.init |
| SlopeWPerDegree | PropertyDeclaration | L427–427 | double? Drilling.Common.Interface.ST_POWER_MEASURE_START.SlopeWPerDegree |
| FindStart | MethodDeclaration | L432–432 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.Common.Interface.IPowerMeasureTable.FindStart(int, double, System.Threading.CancellationToken) |
| SaveMeasurement | MethodDeclaration | L433–433 | void Drilling.Common.Interface.IPowerMeasureTable.SaveMeasurement(int, double, double, System.Threading.CancellationToken) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_sync` · L6–6

[Drilling.Common/Interface/CPowerMeasureService.cs:6–6](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L6-L6)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.Common.Interface.CPowerMeasureService._sync |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 6 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 6 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 6 | variable-initializer | 변수의 초기값을 지정합니다: _sync = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_heads` · L7–7

[Drilling.Common/Interface/CPowerMeasureService.cs:7–7](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L7-L7)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD> Drilling.Common.Interface.CPowerMeasureService._heads |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 7 | variable-initializer | 변수의 초기값을 지정합니다: _heads = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cancellation` · L8–8

[Drilling.Common/Interface/CPowerMeasureService.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.Common.Interface.CPowerMeasureService._cancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_completion` · L9–9

[Drilling.Common/Interface/CPowerMeasureService.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService._completion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 9 | variable-initializer | 변수의 초기값을 지정합니다: _completion = Task.CompletedTask |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageState` · L10–10

[Drilling.Common/Interface/CPowerMeasureService.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureService._stageState |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: _stageState = "IDLE" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_origin` · L11–11

[Drilling.Common/Interface/CPowerMeasureService.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureService._origin |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: _origin = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_runId` · L12–12

[Drilling.Common/Interface/CPowerMeasureService.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureService._runId |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: _runId = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetSnapshot` · L13–17

[Drilling.Common/Interface/CPowerMeasureService.cs:13–17](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L13-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT Drilling.Common.Interface.CPowerMeasureService.GetSnapshot() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L114-L114) | manager.PowerMeasure.GetSnapshot | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:351–351](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L351-L351) | manager.PowerMeasure.GetSnapshot | False |
| [Drilling.UI/CRootView.cs:1422–1422](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/CRootView.cs#L1422-L1422) | _manager.PowerMeasure.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs#L30-L30) | _service.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs:136–136](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs#L136-L136) | _service.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs#L189-L189) | _service.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L53-L53) | .PowerMeasure.GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMain.cs:727–727](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMain.cs#L727-L727) | .GetSnapshot | False |
| [Drilling.UI/Menu/Menus/CMenuMain.cs:843–843](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CMenuMain.cs#L843-L843) | .GetSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.ST_POWER_MEASURE_SNAPSHOT(bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>, string) · Drilling.Common/Interface/CPowerMeasureService.cs:373 |
| 16 | _heads.Values.OrderBy(h => h.Target.HeadNo).ToArray | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_HEAD[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.ToArray<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>() |
| 16 | _heads.Values.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.OrderBy<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, int>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 16 | assignment | 값을 대상에 대입합니다: Origin = _origin |
| 16 | assignment | 값을 대상에 대입합니다: RunId = _runId |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_cancellation is not null, _heads.Values.OrderBy(h => h.Target.HeadNo).ToArray(), _stageState) { Origin = _origin, RunId = _runId } |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _heads.Values.OrderBy(h => h.Target.HeadNo).ToArray() |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _heads.Values.OrderBy(h => h.Target.HeadNo) |
| 16 | return | 호출자에게 값 또는 제어를 반환합니다: return new(_cancellation is not null, _heads.Values.OrderBy(h => h.Target.HeadNo).ToArray(), _stageState) { Origin = _origin, RunId = _runId }; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetSnapshot"]
 N0["L15 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ValidateTargets` · L19–30

[Drilling.Common/Interface/CPowerMeasureService.cs:19–30](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L19-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureService.ValidateTargets(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L65-L65) | CPowerMeasureService.ValidateTargets | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L37-L37) | ValidateTargets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | targets.OrderBy(h => h.HeadNo).ToArray | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.ToArray<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>() |
| 21 | targets.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.OrderBy<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>) |
| 22 | batch.Select(h => h.HeadNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 22 | batch.Select(h => h.HeadNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 22 | batch.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>) |
| 22 | batch.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Any<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, bool>) |
| 22 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 23 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 24 | batch.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Any<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, bool>) |
| 25 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 26 | batch.Select(h => h.PowerMeterNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 26 | batch.Select(h => h.PowerMeterNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 26 | batch.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>) |
| 27 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |
| 28 | batch.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Any<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, bool>) |
| 28 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 29 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.OrderBy(h => h.HeadNo).ToArray() |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.OrderBy(h => h.HeadNo) |
| 21 | local-declaration | 지역 변수를 선언합니다: var batch = targets.OrderBy(h => h.HeadNo).ToArray(); |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: batch = targets.OrderBy(h => h.HeadNo).ToArray() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Select(h => h.HeadNo).Distinct().Count() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Select(h => h.HeadNo).Distinct() |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Select(h => h.HeadNo) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Any(h => h.HeadNo is < 1 or > 8 &#124;&#124; h.PowerMeterNo < 0 &#124;&#124; !double.IsFinite(h.TargetPower) &#124;&#124; h.TargetPower <= 0) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(h.TargetPower) |
| 22 | if | 조건에 따라 분기합니다: if (batch.Length == 0 &#124;&#124; batch.Select(h => h.HeadNo).Distinct().Count() != batch.Length &#124;&#124; batch.Any(h => h.HeadNo is < 1 or > 8 &#124;&#124; h.PowerMeterNo < 0 &#124;&#124; !double.IsFinite(h.TargetPower) &#124;&#124; h.TargetPower <= 0)) |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("Head, PowerMeter 및 0보다 큰 Target Power를 확인해 주세요.") |
| 23 | throw | 예외를 발생/전달합니다: throw new ArgumentException("Head, PowerMeter 및 0보다 큰 Target Power를 확인해 주세요."); |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Any(h => h.Options is not { } options &#124;&#124; options.Mode is not ("ROUGH" or "FINE" or "DETAIL") &#124;&#124; options.SettleTimeMs is < 0 or > 60000 &#124;&#124; options.MeasureCount is < 1 or > 1000 &#124;&#124; options.MeasureIntervalMs is < 0 or… |
| 24 | if | 조건에 따라 분기합니다: if (batch.Any(h => h.Options is not { } options &#124;&#124; options.Mode is not ("ROUGH" or "FINE" or "DETAIL") &#124;&#124; options.SettleTimeMs is < 0 or > 60000 &#124;&#124; options.MeasureCount is < 1 or > 1000 &#124;&#124; options.MeasureIntervalMs is < 0 or…) |
| 25 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("측정 모드, 안정화 시간, 측정 횟수 및 간격을 확인해 주세요.") |
| 25 | throw | 예외를 발생/전달합니다: throw new ArgumentException("측정 모드, 안정화 시간, 측정 횟수 및 간격을 확인해 주세요."); |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Select(h => h.PowerMeterNo).Distinct().Count() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Select(h => h.PowerMeterNo).Distinct() |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Select(h => h.PowerMeterNo) |
| 26 | if | 조건에 따라 분기합니다: if (batch.Select(h => h.PowerMeterNo).Distinct().Count() != batch.Length) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("각 Head에는 서로 다른 전용 PowerMeter가 필요합니다.") |
| 27 | throw | 예외를 발생/전달합니다: throw new ArgumentException("각 Head에는 서로 다른 전용 PowerMeter가 필요합니다."); |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.Any(h => !double.IsFinite(h.Options.Tolerance) &#124;&#124; h.Options.Tolerance < 0 &#124;&#124; h.Options.MaxAttempts is < 1 or > 100 &#124;&#124; h.Options.CoolingTimeMs is < 0 or > 60000) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(h.Options.Tolerance) |
| 28 | if | 조건에 따라 분기합니다: if (batch.Any(h => !double.IsFinite(h.Options.Tolerance) &#124;&#124; h.Options.Tolerance < 0 &#124;&#124; h.Options.MaxAttempts is < 1 or > 100 &#124;&#124; h.Options.CoolingTimeMs is < 0 or > 60000)) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("허용오차, 최대 시도 횟수 및 냉각 시간을 확인해 주세요.") |
| 29 | throw | 예외를 발생/전달합니다: throw new ArgumentException("허용오차, 최대 시도 횟수 및 냉각 시간을 확인해 주세요."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ValidateTargets"]
 N0["L22 if"]
 M -->|포함| N0
 N1["L24 if"]
 M -->|포함| N1
 N2["L26 if"]
 M -->|포함| N2
 N3["L28 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Start` · L32–33

[Drilling.Common/Interface/CPowerMeasureService.cs:32–33](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L32-L33)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Start(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> | None | False /  |
| session | Drilling.Common.Interface.IPowerMeasureSession | None | False /  |
| table | Drilling.Common.Interface.IPowerMeasureTable? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| origin | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 33 | Start | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Start(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, string, System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>?, string?) · Drilling.Common/Interface/CPowerMeasureService.cs:35 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Start(targets, session, table, token, origin, trace: null, runId: null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Start` · L35–54

[Drilling.Common/Interface/CPowerMeasureService.cs:35–54](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L35-L54)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Start(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, string, System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>?, string?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> | None | False /  |
| session | Drilling.Common.Interface.IPowerMeasureSession | None | False /  |
| table | Drilling.Common.Interface.IPowerMeasureTable? | None | True / null |
| token | System.Threading.CancellationToken | None | True / null |
| origin | string | None | True / "MANUAL" |
| trace | System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>? | None | True / null |
| runId | string? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:100–101](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L100-L101) | manager.PowerMeasure.Start | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:33–33](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L33-L33) | Start | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | ValidateTargets | resolved | void Drilling.Common.Interface.CPowerMeasureService.ValidateTargets(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>) · Drilling.Common/Interface/CPowerMeasureService.cs:19 |
| 38 | targets.OrderBy(h => h.HeadNo).ToArray | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.ToArray<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>() |
| 38 | targets.OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.OrderBy<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>) |
| 39 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 43 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 44 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 47 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 47 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 47 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 49 | batch.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.ToDictionary<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) |
| 49 | new ST_POWER_MEASURE_HEAD | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.ST_POWER_MEASURE_HEAD(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, string, double?, double?, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>) · Drilling.Common/Interface/CPowerMeasureService.cs:365 |
| 50 | new TraceContext | resolved | Drilling.Common.Interface.CPowerMeasureService.TraceContext.TraceContext(string, string, System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>?) · Drilling.Common/Interface/CPowerMeasureService.cs:320 |
| 51 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 51 | RunBatch | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.RunBatch(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET[], Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationTokenSource, Drilling.Common.Interface.CPowerMeasureService.TraceContext) · Drilling.Common/Interface/CPowerMeasureService.cs:66 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ValidateTargets(targets) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.OrderBy(h => h.HeadNo).ToArray() |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.OrderBy(h => h.HeadNo) |
| 38 | local-declaration | 지역 변수를 선언합니다: var batch = targets.OrderBy(h => h.HeadNo).ToArray(); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: batch = targets.OrderBy(h => h.HeadNo).ToArray() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(session) |
| 40 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 42 | if | 조건에 따라 분기합니다: if (_cancellation is not null) |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("PowerMeasure가 이미 진행 중입니다.") |
| 43 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("PowerMeasure가 이미 진행 중입니다."); |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 44 | local-declaration | 지역 변수를 선언합니다: var cancellation = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 44 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 45 | assignment | 값을 대상에 대입합니다: _cancellation = cancellation |
| 46 | assignment | 값을 대상에 대입합니다: _origin = origin |
| 47 | assignment | 값을 대상에 대입합니다: _runId = string.IsNullOrWhiteSpace(runId) ? Guid.NewGuid().ToString("N") : runId |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(runId) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 47 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(runId) ? Guid.NewGuid().ToString("N") : runId |
| 48 | assignment | 값을 대상에 대입합니다: _stageState = "CHECKING" |
| 49 | assignment | 값을 대상에 대입합니다: _heads = batch.ToDictionary(h => h.HeadNo, h => new ST_POWER_MEASURE_HEAD(h, "WAITING", null, null, "측정 준비", [])) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: batch.ToDictionary(h => h.HeadNo, h => new ST_POWER_MEASURE_HEAD(h, "WAITING", null, null, "측정 준비", [])) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_POWER_MEASURE_HEAD(h, "WAITING", null, null, "측정 준비", []) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TraceContext(_runId, origin, trace) |
| 50 | local-declaration | 지역 변수를 선언합니다: var evidence = new TraceContext(_runId, origin, trace); |
| 50 | variable-initializer | 변수의 초기값을 지정합니다: evidence = new TraceContext(_runId, origin, trace) |
| 51 | assignment | 값을 대상에 대입합니다: _completion = Task.Run(() => RunBatch(batch, session, table, cancellation, evidence)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => RunBatch(batch, session, table, cancellation, evidence)) |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunBatch(batch, session, table, cancellation, evidence) |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return _completion; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Start"]
 N0["L40 lock"]
 M -->|포함| N0
 N1["L42 if"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L56–63

[Drilling.Common/Interface/CPowerMeasureService.cs:56–63](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L56-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L65-L65) | Stop | False |
| [Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs:201–201](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs#L201-L201) | _service.Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 60 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 58 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 61 | return | 호출자에게 값 또는 제어를 반환합니다: return _completion; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Stop"]
 N0["L58 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisposeAsync` · L65–65

[Drilling.Common/Interface/CPowerMeasureService.cs:65–65](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L65-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureService.DisposeAsync() |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.ValueTask |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Managers/CManager.cs:240–240](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Managers/CManager.cs#L240-L240) | PowerMeasure.DisposeAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 65 | Stop().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 65 | Stop | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Stop() · Drilling.Common/Interface/CPowerMeasureService.cs:56 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 65 | await | 비동기 완료를 기다립니다: await Stop().ConfigureAwait(false) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stop().ConfigureAwait(false) |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stop() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunBatch` · L66–109

[Drilling.Common/Interface/CPowerMeasureService.cs:66–109](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L66-L109)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.RunBatch(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET[], Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationTokenSource, Drilling.Common.Interface.CPowerMeasureService.TraceContext) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| targets | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET[] | None | False /  |
| session | Drilling.Common.Interface.IPowerMeasureSession | None | False /  |
| table | Drilling.Common.Interface.IPowerMeasureTable? | None | False /  |
| cancellation | System.Threading.CancellationTokenSource | None | False /  |
| evidence | Drilling.Common.Interface.CPowerMeasureService.TraceContext | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L51-L51) | RunBatch | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 70 | session.CheckStageReady(cancellation.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 70 | session.CheckStageReady | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.CheckStageReady(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:381 |
| 71 | cancellation.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 74 | Task.WhenAll(targets.Select(target => RunHead(target, session, table, cancellation.Token, evidence))).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<bool[]> System.Threading.Tasks.Task<bool[]>.ConfigureAwait(bool) |
| 74 | Task.WhenAll | resolved | System.Threading.Tasks.Task<bool[]> System.Threading.Tasks.Task.WhenAll<bool>(System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task<bool>>) |
| 74 | targets.Select | resolved | System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task<bool>> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task<bool>>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task<bool>>) |
| 74 | RunHead | resolved | System.Threading.Tasks.Task<bool> Drilling.Common.Interface.CPowerMeasureService.RunHead(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, Drilling.Common.Interface.CPowerMeasureService.TraceContext) · Drilling.Common/Interface/CPowerMeasureService.cs:111 |
| 86 | _heads.ToArray | resolved | System.Collections.Generic.KeyValuePair<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>[] System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>>.ToArray<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>>() |
| 98 | _heads.ToArray | resolved | System.Collections.Generic.KeyValuePair<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>[] System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>>.ToArray<System.Collections.Generic.KeyValuePair<int, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>>() |
| 106 | cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 68 | try | 예외 처리 범위입니다: try |
| 70 | await | 비동기 완료를 기다립니다: await session.CheckStageReady(cancellation.Token).ConfigureAwait(false) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.CheckStageReady(cancellation.Token).ConfigureAwait(false) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.CheckStageReady(cancellation.Token) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Token.ThrowIfCancellationRequested() |
| 72 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 73 | assignment | 값을 대상에 대입합니다: _stageState = "COMPLETE" |
| 74 | await | 비동기 완료를 기다립니다: await Task.WhenAll(targets.Select(target => RunHead(target, session, table, cancellation.Token, evidence))).ConfigureAwait(false) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(target => RunHead(target, session, table, cancellation.Token, evidence))).ConfigureAwait(false) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(target => RunHead(target, session, table, cancellation.Token, evidence))) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(target => RunHead(target, session, table, cancellation.Token, evidence)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunHead(target, session, table, cancellation.Token, evidence) |
| 76 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (cancellation.IsCancellationRequested) |
| 78 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 79 | assignment | 값을 대상에 대입합니다: _stageState = "STOPPED" |
| 81 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 83 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 85 | assignment | 값을 대상에 대입합니다: _stageState = "ERROR" |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _heads.ToArray() |
| 86 | foreach | 컬렉션 요소를 순회합니다: foreach (var(head, state)in _heads.ToArray()) if (state.State == "WAITING") _heads[head] = state with { State = "ERROR", Message = $"측정 준비 실패: {error.Message}"}; |
| 87 | if | 조건에 따라 분기합니다: if (state.State == "WAITING") |
| 88 | assignment | 값을 대상에 대입합니다: _heads[head] = state with { State = "ERROR", Message = $"측정 준비 실패: {error.Message}"} |
| 90 | assignment | 값을 대상에 대입합니다: State = "ERROR" |
| 91 | assignment | 값을 대상에 대입합니다: Message = $"측정 준비 실패: {error.Message}" |
| 94 | finally | 종료 정리 구간입니다: finally |
| 96 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _heads.ToArray() |
| 98 | foreach | 컬렉션 요소를 순회합니다: foreach (var(head, state)in _heads.ToArray()) if (state.State == "WAITING") _heads[head] = state with { State = "STOPPED", Message = "대기 작업 취소" }; |
| 99 | if | 조건에 따라 분기합니다: if (state.State == "WAITING") |
| 100 | assignment | 값을 대상에 대입합니다: _heads[head] = state with { State = "STOPPED", Message = "대기 작업 취소" } |
| 102 | assignment | 값을 대상에 대입합니다: State = "STOPPED" |
| 103 | assignment | 값을 대상에 대입합니다: Message = "대기 작업 취소" |
| 105 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Dispose() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunBatch"]
 N0["L68 try"]
 M -->|포함| N0
 N1["L72 lock"]
 N0 -->|포함| N1
 N2["L76 catch"]
 N0 -->|포함| N2
 N3["L78 lock"]
 N2 -->|포함| N3
 N4["L81 catch"]
 N0 -->|포함| N4
 N5["L83 lock"]
 N4 -->|포함| N5
 N6["L86 foreach"]
 N5 -->|포함| N6
 N7["L87 if"]
 N6 -->|포함| N7
 N8["L94 finally"]
 N0 -->|포함| N8
 N9["L96 lock"]
 N8 -->|포함| N9
 N10["L98 foreach"]
 N9 -->|포함| N10
 N11["L99 if"]
 N10 -->|포함| N11
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunHead` · L111–270

[Drilling.Common/Interface/CPowerMeasureService.cs:111–270](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L111-L270)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<bool> Drilling.Common.Interface.CPowerMeasureService.RunHead(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, Drilling.Common.Interface.CPowerMeasureService.TraceContext) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<bool> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| session | Drilling.Common.Interface.IPowerMeasureSession | None | False /  |
| table | Drilling.Common.Interface.IPowerMeasureTable? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| evidence | Drilling.Common.Interface.CPowerMeasureService.TraceContext | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L74-L74) | RunHead | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 114 | new List<ST_POWER_MEASURE_SAMPLE> | resolved | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.List() |
| 120 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 121 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 122 | session.Prepare(target, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 122 | session.Prepare | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.Prepare(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:382 |
| 123 | .FindStart | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.Common.Interface.IPowerMeasureTable.FindStart(int, double, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:432 |
| 123 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_START.ST_POWER_MEASURE_START(double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:421 |
| 124 | session.GetAttenuatorPosition(target, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<double> System.Threading.Tasks.Task<double>.ConfigureAwait(bool) |
| 124 | session.GetAttenuatorPosition | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.IPowerMeasureSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:384 |
| 125 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 126 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 127 | Update | resolved | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) · Drilling.Common/Interface/CPowerMeasureService.cs:331 |
| 128 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 133 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 138 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 140 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 141 | session.MoveAttenuator(target, angle, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 141 | session.MoveAttenuator | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.MoveAttenuator(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, double, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:385 |
| 142 | session.GetAttenuatorPosition(target, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<double> System.Threading.Tasks.Task<double>.ConfigureAwait(bool) |
| 142 | session.GetAttenuatorPosition | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.IPowerMeasureSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:384 |
| 143 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 146 | Update | resolved | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) · Drilling.Common/Interface/CPowerMeasureService.cs:331 |
| 147 | new List<double> | resolved | System.Collections.Generic.List<double>.List() |
| 149 | session.BeginMeasurement(target, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 149 | session.BeginMeasurement | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.BeginMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:386 |
| 152 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 153 | Task.Delay(options.SettleTimeMs, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 153 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 156 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 157 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 158 | session.ReadPower(target, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<double> System.Threading.Tasks.Task<double>.ConfigureAwait(bool) |
| 158 | session.ReadPower | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.IPowerMeasureSession.ReadPower(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:388 |
| 159 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 160 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 161 | values.Add | resolved | void System.Collections.Generic.List<double>.Add(double) |
| 164 | Task.Delay(options.MeasureIntervalMs, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 164 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 168 | session.EndMeasurement(target).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 168 | session.EndMeasurement | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) · Drilling.Common/Interface/CPowerMeasureService.cs:387 |
| 171 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 172 | Task.Delay(options.CoolingTimeMs, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 172 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 174 | values.Average | resolved | double System.Collections.Generic.IEnumerable<double>.Average() |
| 176 | Math.Abs | resolved | double System.Math.Abs(double) |
| 177 | new ST_POWER_MEASURE_SAMPLE | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.ST_POWER_MEASURE_SAMPLE(int, double, double, double, string) · Drilling.Common/Interface/CPowerMeasureService.cs:358 |
| 179 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<double> System.Array.AsReadOnly<double>(double[]) |
| 179 | values.ToArray | resolved | double[] System.Collections.Generic.List<double>.ToArray() |
| 182 | samples.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.Add(Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE) |
| 183 | Update | resolved | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) · Drilling.Common/Interface/CPowerMeasureService.cs:331 |
| 183 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Array.AsReadOnly<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>(Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE[]) |
| 183 | samples.ToArray | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE[] System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.ToArray() |
| 184 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 185 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 189 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 195 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 199 | NextDecision | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Drilling.Common.Interface.CPowerMeasureService.NextDecision(System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>, double) · Drilling.Common/Interface/CPowerMeasureService.cs:272 |
| 200 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 206 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 210 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 216 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 217 | session.Finish(target).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 217 | session.Finish | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.Finish(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) · Drilling.Common/Interface/CPowerMeasureService.cs:389 |
| 218 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 222 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 231 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 234 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 236 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 237 | table.SaveMeasurement | resolved · 동적 구현 선택 가능 | void Drilling.Common.Interface.IPowerMeasureTable.SaveMeasurement(int, double, double, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:433 |
| 238 | Update | resolved | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) · Drilling.Common/Interface/CPowerMeasureService.cs:331 |
| 239 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |
| 242 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 246 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |
| 250 | Update | resolved | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) · Drilling.Common/Interface/CPowerMeasureService.cs:331 |
| 251 | State | resolved | void State(string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:256 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 113 | local-declaration | 지역 변수를 선언합니다: var options = target.Options; |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: options = target.Options |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_POWER_MEASURE_SAMPLE>() |
| 114 | local-declaration | 지역 변수를 선언합니다: var samples = new List<ST_POWER_MEASURE_SAMPLE>(); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: samples = new List<ST_POWER_MEASURE_SAMPLE>() |
| 115 | local-declaration | 지역 변수를 선언합니다: var clean = true; |
| 115 | variable-initializer | 변수의 초기값을 지정합니다: clean = true |
| 116 | local-declaration | 지역 변수를 선언합니다: var reachedTarget = false; |
| 116 | variable-initializer | 변수의 초기값을 지정합니다: reachedTarget = false |
| 117 | local-declaration | 지역 변수를 선언합니다: var currentAttempt = 0; |
| 117 | variable-initializer | 변수의 초기값을 지정합니다: currentAttempt = 0 |
| 118 | try | 예외 처리 범위입니다: try |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("POSITIONING", "Head 측정 위치 이동") |
| 122 | await | 비동기 완료를 기다립니다: await session.Prepare(target, token).ConfigureAwait(false) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Prepare(target, token).ConfigureAwait(false) |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Prepare(target, token) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .FindStart(target.HeadNo, target.TargetPower, token) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null, "PowerTable 값 없음") |
| 123 | local-declaration | 지역 변수를 선언합니다: var start = table?.FindStart(target.HeadNo, target.TargetPower, token) ?? new(null, "PowerTable 값 없음"); |
| 123 | variable-initializer | 변수의 초기값을 지정합니다: start = table?.FindStart(target.HeadNo, target.TargetPower, token) ?? new(null, "PowerTable 값 없음") |
| 124 | await | 비동기 완료를 기다립니다: await session.GetAttenuatorPosition(target, token).ConfigureAwait(false) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetAttenuatorPosition(target, token).ConfigureAwait(false) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetAttenuatorPosition(target, token) |
| 124 | local-declaration | 지역 변수를 선언합니다: var angle = start.Angle ?? await session.GetAttenuatorPosition(target, token).ConfigureAwait(false); |
| 124 | variable-initializer | 변수의 초기값을 지정합니다: angle = start.Angle ?? await session.GetAttenuatorPosition(target, token).ConfigureAwait(false) |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(angle) |
| 125 | if | 조건에 따라 분기합니다: if (!double.IsFinite(angle) &#124;&#124; angle is < 0 or > 360) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("유효한 현재 ATT 위치를 확인할 수 없습니다.") |
| 126 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("유효한 현재 ATT 위치를 확인할 수 없습니다."); |
| 127 | assignment | 값을 대상에 대입합니다: InitialAngle = angle |
| 127 | assignment | 값을 대상에 대입합니다: StartDetail = start.Angle.HasValue ? $"PowerTable 보간/조회 → {angle:0.####}°" : $"현재 ATT {angle:0.####}°에서 측정 ({start.Detail})" |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Update(target.HeadNo, h => h with { InitialAngle = angle, StartDetail = start.Angle.HasValue ? $"PowerTable 보간/조회 → {angle:0.####}°" : $"현재 ATT {angle:0.####}°에서 측정 ({start.Detail})" }) |
| 127 | conditional-expression | 조건에 따라 결과식을 선택합니다: start.Angle.HasValue ? $"PowerTable 보간/조회 → {angle:0.####}°" : $"현재 ATT {angle:0.####}°에서 측정 ({start.Detail})" |
| 128 | conditional-expression | 조건에 따라 결과식을 선택합니다: start.Angle.HasValue ? null : angle |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("START", start.Detail, requested: start.Angle, actual: start.Angle.HasValue ? null : angle, start: start with { Kind = start.Angle.HasValue ? start.Kind : "CURRENT_FALLBACK" }) |
| 129 | assignment | 값을 대상에 대입합니다: Kind = start.Angle.HasValue ? start.Kind : "CURRENT_FALLBACK" |
| 129 | conditional-expression | 조건에 따라 결과식을 선택합니다: start.Angle.HasValue ? start.Kind : "CURRENT_FALLBACK" |
| 130 | variable-initializer | 변수의 초기값을 지정합니다: attempt = 1 |
| 130 | for | 초기화·조건·증감이 있는 반복입니다: for (var attempt = 1; attempt <= options.MaxAttempts; attempt++) |
| 132 | assignment | 값을 대상에 대입합니다: currentAttempt = attempt |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 134 | local-declaration | 지역 변수를 선언합니다: double? requestedAngle = null; |
| 134 | variable-initializer | 변수의 초기값을 지정합니다: requestedAngle = null |
| 136 | if | 조건에 따라 분기합니다: if (attempt > 1 &#124;&#124; start.Angle.HasValue) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("MOVING", $"ATT {angle:0.####}° 이동") |
| 139 | assignment | 값을 대상에 대입합니다: requestedAngle = angle |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("MOVE_REQUEST", "목표 각도 명령 전; 실제 이동 완료 아님", requested: requestedAngle) |
| 141 | await | 비동기 완료를 기다립니다: await session.MoveAttenuator(target, angle, token).ConfigureAwait(false) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.MoveAttenuator(target, angle, token).ConfigureAwait(false) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.MoveAttenuator(target, angle, token) |
| 142 | assignment | 값을 대상에 대입합니다: angle = await session.GetAttenuatorPosition(target, token).ConfigureAwait(false) |
| 142 | await | 비동기 완료를 기다립니다: await session.GetAttenuatorPosition(target, token).ConfigureAwait(false) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetAttenuatorPosition(target, token).ConfigureAwait(false) |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.GetAttenuatorPosition(target, token) |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("MOVE_CONFIRMED", "이동 후 측정 전 ATT 위치 확인", requested: requestedAngle, actual: angle) |
| 146 | assignment | 값을 대상에 대입합니다: Angle = angle |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Update(target.HeadNo, h => h with { Angle = angle }) |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<double>() |
| 147 | local-declaration | 지역 변수를 선언합니다: var values = new List<double>(); |
| 147 | variable-initializer | 변수의 초기값을 지정합니다: values = new List<double>() |
| 148 | local-declaration | 지역 변수를 선언합니다: DateTimeOffset? lastReadCompletedAtUtc = null; |
| 148 | variable-initializer | 변수의 초기값을 지정합니다: lastReadCompletedAtUtc = null |
| 149 | await | 비동기 완료를 기다립니다: await session.BeginMeasurement(target, token).ConfigureAwait(false) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.BeginMeasurement(target, token).ConfigureAwait(false) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.BeginMeasurement(target, token) |
| 150 | try | 예외 처리 범위입니다: try |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("SETTLING", "레이저 출사 · 안정화 대기") |
| 153 | await | 비동기 완료를 기다립니다: await Task.Delay(options.SettleTimeMs, token).ConfigureAwait(false) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(options.SettleTimeMs, token).ConfigureAwait(false) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(options.SettleTimeMs, token) |
| 154 | variable-initializer | 변수의 초기값을 지정합니다: i = 0 |
| 154 | for | 초기화·조건·증감이 있는 반복입니다: for (var i = 0; i < options.MeasureCount; i++) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("MEASURING", $"Attempt {attempt} · Sample {i + 1}/{options.MeasureCount}") |
| 158 | await | 비동기 완료를 기다립니다: await session.ReadPower(target, token).ConfigureAwait(false) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.ReadPower(target, token).ConfigureAwait(false) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.ReadPower(target, token) |
| 158 | local-declaration | 지역 변수를 선언합니다: var value = await session.ReadPower(target, token).ConfigureAwait(false); |
| 158 | variable-initializer | 변수의 초기값을 지정합니다: value = await session.ReadPower(target, token).ConfigureAwait(false) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 159 | if | 조건에 따라 분기합니다: if (!double.IsFinite(value) &#124;&#124; value < 0) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("유효하지 않은 파워 측정값입니다.") |
| 160 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("유효하지 않은 파워 측정값입니다."); |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Add(value) |
| 162 | assignment | 값을 대상에 대입합니다: lastReadCompletedAtUtc = DateTimeOffset.UtcNow |
| 163 | if | 조건에 따라 분기합니다: if (i + 1 < options.MeasureCount) |
| 164 | await | 비동기 완료를 기다립니다: await Task.Delay(options.MeasureIntervalMs, token).ConfigureAwait(false) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(options.MeasureIntervalMs, token).ConfigureAwait(false) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(options.MeasureIntervalMs, token) |
| 168 | await | 비동기 완료를 기다립니다: await session.EndMeasurement(target).ConfigureAwait(false) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.EndMeasurement(target).ConfigureAwait(false) |
| 168 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.EndMeasurement(target) |
| 168 | finally | 종료 정리 구간입니다: finally |
| 169 | if | 조건에 따라 분기합니다: if (options.CoolingTimeMs > 0) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("COOLING", "레이저 OFF · 냉각 대기") |
| 172 | await | 비동기 완료를 기다립니다: await Task.Delay(options.CoolingTimeMs, token).ConfigureAwait(false) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(options.CoolingTimeMs, token).ConfigureAwait(false) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(options.CoolingTimeMs, token) |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.Average() |
| 174 | local-declaration | 지역 변수를 선언합니다: var power = values.Average(); |
| 174 | variable-initializer | 변수의 초기값을 지정합니다: power = values.Average() |
| 175 | local-declaration | 지역 변수를 선언합니다: var error = power - target.TargetPower; |
| 175 | variable-initializer | 변수의 초기값을 지정합니다: error = power - target.TargetPower |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(error) |
| 176 | conditional-expression | 조건에 따라 결과식을 선택합니다: Math.Abs(error) <= options.Tolerance ? "OK" : error < 0 ? "LOW" : "HIGH" |
| 176 | conditional-expression | 조건에 따라 결과식을 선택합니다: error < 0 ? "LOW" : "HIGH" |
| 176 | local-declaration | 지역 변수를 선언합니다: var result = Math.Abs(error) <= options.Tolerance ? "OK" : error < 0 ? "LOW" : "HIGH"; |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: result = Math.Abs(error) <= options.Tolerance ? "OK" : error < 0 ? "LOW" : "HIGH" |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_POWER_MEASURE_SAMPLE(attempt, angle, power, error, result) { Readings = Array.AsReadOnly(values.ToArray()), MeasuredAtUtc = lastReadCompletedAtUtc, RequestedAngle = requestedAngle, MoveRequested = requestedAngle.H… |
| 177 | local-declaration | 지역 변수를 선언합니다: var sample = new ST_POWER_MEASURE_SAMPLE(attempt, angle, power, error, result) { Readings = Array.AsReadOnly(values.ToArray()), MeasuredAtUtc = lastReadCompletedAtUtc, RequestedAngle = requestedAngle, MoveRequested = requestedAngl |
| 177 | variable-initializer | 변수의 초기값을 지정합니다: sample = new ST_POWER_MEASURE_SAMPLE(attempt, angle, power, error, result) { Readings = Array.AsReadOnly(values.ToArray()), MeasuredAtUtc = lastReadCompletedAtUtc, RequestedAngle = requestedAngle, MoveRequested = requestedAngle.Ha |
| 179 | assignment | 값을 대상에 대입합니다: Readings = Array.AsReadOnly(values.ToArray()) |
| 179 | assignment | 값을 대상에 대입합니다: MeasuredAtUtc = lastReadCompletedAtUtc |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(values.ToArray()) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.ToArray() |
| 180 | assignment | 값을 대상에 대입합니다: RequestedAngle = requestedAngle |
| 180 | assignment | 값을 대상에 대입합니다: MoveRequested = requestedAngle.HasValue |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Add(sample) |
| 183 | assignment | 값을 대상에 대입합니다: Power = power |
| 183 | assignment | 값을 대상에 대입합니다: Samples = Array.AsReadOnly(samples.ToArray()) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Update(target.HeadNo, h => h with { Power = power, Samples = Array.AsReadOnly(samples.ToArray()) }) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(samples.ToArray()) |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.ToArray() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("MEASURED", "평균 W와 목표 차이 판정; 각도는 측정 전 확인값", requested: requestedAngle, actual: angle, measurement: sample) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 186 | if | 조건에 따라 분기합니다: if (result == "OK") |
| 188 | assignment | 값을 대상에 대입합니다: reachedTarget = true |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("FINISHING", "목표 출력 도달 · 종료 처리 중") |
| 190 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 193 | if | 조건에 따라 분기합니다: if (attempt == options.MaxAttempts) |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("NG", "최대 시도 횟수 내 목표 출력에 도달하지 못했습니다.") |
| 196 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NextDecision(samples, target.TargetPower) |
| 199 | local-declaration | 지역 변수를 선언합니다: var decision = NextDecision(samples, target.TargetPower); |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: decision = NextDecision(samples, target.TargetPower) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("CORRECTION_DECISION", decision.Detail, actual: angle, decision: decision) |
| 201 | assignment | 값을 대상에 대입합니다: angle = decision.NextAngle |
| 204 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("STOPPED", "측정 중지") |
| 208 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("ERROR", error.Message) |
| 212 | finally | 종료 정리 구간입니다: finally |
| 214 | try | 예외 처리 범위입니다: try |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("FINISH_REQUEST", "레이저 OFF 및 미완료 ATT 정리 요청") |
| 217 | await | 비동기 완료를 기다립니다: await session.Finish(target).ConfigureAwait(false) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Finish(target).ConfigureAwait(false) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: session.Finish(target) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("FINISH_CONFIRMED", "Head 종료 처리 완료; Table/Recipe 저장 완료와 별도") |
| 220 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("ERROR", $"측정 종료 처리 실패: {error.Message}") |
| 223 | assignment | 값을 대상에 대입합니다: clean = false |
| 227 | if | 조건에 따라 분기합니다: if (reachedTarget && clean) |
| 229 | try | 예외 처리 범위입니다: try |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 232 | if | 조건에 따라 분기합니다: if (table is not null) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("SAVING", "PowerTable 업데이트 중") |
| 235 | local-declaration | 지역 변수를 선언합니다: var sample = samples[^1]; |
| 235 | variable-initializer | 변수의 초기값을 지정합니다: sample = samples[^1] |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("TABLE_SAVE_REQUEST", "최종 실측 W와 확인 각도를 저장 요청", actual: sample.Angle, measurement: sample) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: table.SaveMeasurement(target.HeadNo, sample.Angle, sample.Power, token) |
| 238 | assignment | 값을 대상에 대입합니다: TableState = "UPDATED" |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Update(target.HeadNo, h => h with { TableState = "UPDATED" }) |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("TABLE_SAVED", "Head PowerTable 저장 완료; Recipe 저장 완료 아님", actual: sample.Angle, measurement: sample) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("OK", table is null ? "목표 출력 도달" : "목표 출력 도달 · PowerTable 업데이트 완료") |
| 242 | conditional-expression | 조건에 따라 결과식을 선택합니다: table is null ? "목표 출력 도달" : "목표 출력 도달 · PowerTable 업데이트 완료" |
| 244 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("STOPPED", "측정 중지 · PowerTable 저장 취소") |
| 248 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 250 | assignment | 값을 대상에 대입합니다: TableState = "ERROR" |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Update(target.HeadNo, h => h with { TableState = "ERROR" }) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: State("ERROR", $"목표 출력 도달 / PowerTable 저장 실패: {error.Message}") |
| 255 | return | 호출자에게 값 또는 제어를 반환합니다: return clean; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunHead"]
 N0["L118 try"]
 M -->|포함| N0
 N1["L125 if"]
 N0 -->|포함| N1
 N2["L130 for"]
 N0 -->|포함| N2
 N3["L136 if"]
 N2 -->|포함| N3
 N4["L150 try"]
 N2 -->|포함| N4
 N5["L154 for"]
 N4 -->|포함| N5
 N6["L159 if"]
 N5 -->|포함| N6
 N7["L163 if"]
 N5 -->|포함| N7
 N8["L168 finally"]
 N4 -->|포함| N8
 N9["L169 if"]
 N2 -->|포함| N9
 N10["L186 if"]
 N2 -->|포함| N10
 N11["L193 if"]
 N2 -->|포함| N11
 N12["L204 catch"]
 N0 -->|포함| N12
 N13["L208 catch"]
 N0 -->|포함| N13
 N14["L212 finally"]
 N0 -->|포함| N14
 N15["L214 try"]
 N14 -->|포함| N15
 N16["L220 catch"]
 N15 -->|포함| N16
 N17["L227 if"]
 M -->|포함| N17
 N18["L229 try"]
 N17 -->|포함| N18
 N19["L232 if"]
 N18 -->|포함| N19
 N20["L244 catch"]
 N18 -->|포함| N20
 N21["L248 catch"]
 N18 -->|포함| N21
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `State` · L256–260

[Drilling.Common/Interface/CPowerMeasureService.cs:256–260](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L256-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void State(string, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | string | None | False /  |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L121-L121) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:138–138](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L138-L138) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L152-L152) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:157–157](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L157-L157) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L171-L171) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:189–189](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L189-L189) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L195-L195) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L206-L206) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L210-L210) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L222-L222) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:234–234](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L234-L234) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L242-L242) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:246–246](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L246-L246) | State | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:251–251](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L251-L251) | State | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 258 | Update | resolved | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) · Drilling.Common/Interface/CPowerMeasureService.cs:331 |
| 259 | Emit | resolved | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) · Drilling.Common/Interface/CPowerMeasureService.cs:261 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 258 | assignment | 값을 대상에 대입합니다: State = state |
| 258 | assignment | 값을 대상에 대입합니다: Message = message |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Update(target.HeadNo, h => h with { State = state, Message = message }) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Emit("HEAD_" + state, message) |
| 259 | if | 조건에 따라 분기합니다: if (state is "ERROR" or "STOPPED" or "NG" or "OK") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["State"]
 N0["L259 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Emit` · L261–269

[Drilling.Common/Interface/CPowerMeasureService.cs:261–269](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L261-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Emit(string, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?, Drilling.Common.Interface.ST_POWER_MEASURE_START?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| detail | string | None | False /  |
| requested | double? | None | True / null |
| actual | double? | None | True / null |
| measurement | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? | None | True / null |
| decision | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? | None | True / null |
| start | Drilling.Common.Interface.ST_POWER_MEASURE_START? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:128–129](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L128-L129) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L140-L140) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L143-L143) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:184–184](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L184-L184) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L200-L200) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L216-L216) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L218-L218) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:236–236](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L236-L236) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:239–239](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L239-L239) | Emit | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L259-L259) | Emit | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 264 | evidence.Create | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE Drilling.Common.Interface.CPowerMeasureService.TraceContext.Create(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int, string, string) · Drilling.Common/Interface/CPowerMeasureService.cs:325 |
| 266 | Update | resolved | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) · Drilling.Common/Interface/CPowerMeasureService.cs:331 |
| 266 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> System.Array.AsReadOnly<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE[]) |
| 266 | h.Trace.Append(entry).ToArray | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.ToArray<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>() |
| 266 | h.Trace.Append | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.Append<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |
| 268 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.Invoke(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: evidence.Create(target, currentAttempt, name, detail) |
| 264 | local-declaration | 지역 변수를 선언합니다: var entry = evidence.Create(target, currentAttempt, name, detail) with { RequestedAngle = requested, ActualAngle = actual, Measurement = measurement, Decision = decision, Start = start }; |
| 264 | variable-initializer | 변수의 초기값을 지정합니다: entry = evidence.Create(target, currentAttempt, name, detail) with { RequestedAngle = requested, ActualAngle = actual, Measurement = measurement, Decision = decision, Start = start } |
| 265 | assignment | 값을 대상에 대입합니다: RequestedAngle = requested |
| 265 | assignment | 값을 대상에 대입합니다: ActualAngle = actual |
| 265 | assignment | 값을 대상에 대입합니다: Measurement = measurement |
| 265 | assignment | 값을 대상에 대입합니다: Decision = decision |
| 265 | assignment | 값을 대상에 대입합니다: Start = start |
| 266 | assignment | 값을 대상에 대입합니다: Trace = Array.AsReadOnly(h.Trace.Append(entry).ToArray()) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Update(target.HeadNo, h => h with { Trace = Array.AsReadOnly(h.Trace.Append(entry).ToArray()) }) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(h.Trace.Append(entry).ToArray()) |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: h.Trace.Append(entry).ToArray() |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: h.Trace.Append(entry) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(entry) |
| 268 | catch | 지정 예외를 처리합니다: catch  |
| 268 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Emit"]
 N0["L268 catch"]
 M -->|포함| N0
 N1["L268 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NextDecision` · L272–318

[Drilling.Common/Interface/CPowerMeasureService.cs:272–318](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L272-L318)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Drilling.Common.Interface.CPowerMeasureService.NextDecision(System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>, double) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| samples | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> | None | False /  |
| target | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:199–199](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L199-L199) | NextDecision | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 281 | samples.Where(s => s.Power < target).OrderByDescending(s => s.Power).FirstOrDefault | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.FirstOrDefault<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>() |
| 281 | samples.Where(s => s.Power < target).OrderByDescending | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.OrderByDescending<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>) |
| 281 | samples.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.Where<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, bool>) |
| 282 | samples.Where(s => s.Power > target).OrderBy(s => s.Power).FirstOrDefault | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.FirstOrDefault<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>() |
| 282 | samples.Where(s => s.Power > target).OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.OrderBy<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>) |
| 282 | samples.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.Where<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, bool>) |
| 286 | Decision | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Decision(string, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, double, double, double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:276 |
| 286 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 288 | samples.MinBy | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.MinBy<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>) |
| 288 | Math.Abs | resolved | double System.Math.Abs(double) |
| 289 | samples.Where(s => s.Angle != best.Angle && Math.Abs(s.Power - best.Power) > 1e-9).MinBy | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.MinBy<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>) |
| 289 | samples.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.Where<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, bool>) |
| 289 | Math.Abs | resolved | double System.Math.Abs(double) |
| 289 | Math.Abs | resolved | double System.Math.Abs(double) |
| 294 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 295 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 295 | samples.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.All<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, bool>) |
| 295 | Math.Abs | resolved | double System.Math.Abs(double) |
| 296 | Decision | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Decision(string, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, double, double, double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:276 |
| 302 | samples.Where(s => s.Angle != best.Angle).MinBy | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.MinBy<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, double>) |
| 302 | samples.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.Where<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, bool>) |
| 302 | Math.Abs | resolved | double System.Math.Abs(double) |
| 312 | Math.Clamp | resolved | double System.Math.Clamp(double, double, double) |
| 313 | samples.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.All<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, bool>) |
| 313 | Math.Abs | resolved | double System.Math.Abs(double) |
| 314 | Decision | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Decision(string, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, double, double, double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:276 |
| 317 | Decision | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Decision(string, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, double, double, double?, string) · Drilling.Common/Interface/CPowerMeasureService.cs:276 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 274 | local-declaration | 지역 변수를 선언합니다: var current = samples[^1].Angle; |
| 274 | variable-initializer | 변수의 초기값을 지정합니다: current = samples[^1].Angle |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Power < target).OrderByDescending(s => s.Power).FirstOrDefault() |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Power < target).OrderByDescending(s => s.Power) |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Power < target) |
| 281 | local-declaration | 지역 변수를 선언합니다: var below = samples.Where(s => s.Power < target).OrderByDescending(s => s.Power).FirstOrDefault(); |
| 281 | variable-initializer | 변수의 초기값을 지정합니다: below = samples.Where(s => s.Power < target).OrderByDescending(s => s.Power).FirstOrDefault() |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Power > target).OrderBy(s => s.Power).FirstOrDefault() |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Power > target).OrderBy(s => s.Power) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Power > target) |
| 282 | local-declaration | 지역 변수를 선언합니다: var above = samples.Where(s => s.Power > target).OrderBy(s => s.Power).FirstOrDefault(); |
| 282 | variable-initializer | 변수의 초기값을 지정합니다: above = samples.Where(s => s.Power > target).OrderBy(s => s.Power).FirstOrDefault() |
| 283 | if | 조건에 따라 분기합니다: if (below is not null && above is not null) |
| 285 | local-declaration | 지역 변수를 선언합니다: var raw = below.Angle + (target - below.Power) * (above.Angle - below.Angle) / (above.Power - below.Power); |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: raw = below.Angle + (target - below.Power) * (above.Angle - below.Angle) / (above.Power - below.Power) |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Decision("BRACKET", below, above, raw, Math.Clamp(raw, 0, 360), null, "목표 W 양쪽 실측점 사이 선형 보간") |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(raw, 0, 360) |
| 286 | return | 호출자에게 값 또는 제어를 반환합니다: return Decision("BRACKET", below, above, raw, Math.Clamp(raw, 0, 360), null, "목표 W 양쪽 실측점 사이 선형 보간"); |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.MinBy(s => Math.Abs(s.Error)) |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(s.Error) |
| 288 | local-declaration | 지역 변수를 선언합니다: var best = samples.MinBy(s => Math.Abs(s.Error))!; |
| 288 | variable-initializer | 변수의 초기값을 지정합니다: best = samples.MinBy(s => Math.Abs(s.Error))! |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Angle != best.Angle && Math.Abs(s.Power - best.Power) > 1e-9).MinBy(s => Math.Abs(s.Angle - best.Angle)) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Angle != best.Angle && Math.Abs(s.Power - best.Power) > 1e-9) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(s.Power - best.Power) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(s.Angle - best.Angle) |
| 289 | local-declaration | 지역 변수를 선언합니다: var other = samples.Where(s => s.Angle != best.Angle && Math.Abs(s.Power - best.Power) > 1e-9).MinBy(s => Math.Abs(s.Angle - best.Angle)); |
| 289 | variable-initializer | 변수의 초기값을 지정합니다: other = samples.Where(s => s.Angle != best.Angle && Math.Abs(s.Power - best.Power) > 1e-9).MinBy(s => Math.Abs(s.Angle - best.Angle)) |
| 290 | if | 조건에 따라 분기합니다: if (other is not null) |
| 293 | local-declaration | 지역 변수를 선언합니다: var raw = best.Angle + (target - best.Power) * (other.Angle - best.Angle) / (other.Power - best.Power); |
| 293 | variable-initializer | 변수의 초기값을 지정합니다: raw = best.Angle + (target - best.Power) * (other.Angle - best.Angle) / (other.Power - best.Power) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(raw, 0, 360) |
| 294 | local-declaration | 지역 변수를 선언합니다: var estimate = Math.Clamp(raw, 0, 360); |
| 294 | variable-initializer | 변수의 초기값을 지정합니다: estimate = Math.Clamp(raw, 0, 360) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(estimate) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.All(s => Math.Abs(s.Angle - estimate) > 0.000001) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(s.Angle - estimate) |
| 295 | if | 조건에 따라 분기합니다: if (double.IsFinite(estimate) && samples.All(s => Math.Abs(s.Angle - estimate) > 0.000001)) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Decision("SECANT", best, other, raw, estimate, null, "목표에 가장 가까운 점과 인접 실측점의 signed W/deg로 예측") |
| 296 | return | 호출자에게 값 또는 제어를 반환합니다: return Decision("SECANT", best, other, raw, estimate, null, "목표에 가장 가까운 점과 인접 실측점의 signed W/deg로 예측"); |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Angle != best.Angle).MinBy(s => Math.Abs(s.Angle - best.Angle)) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(s => s.Angle != best.Angle) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(s.Angle - best.Angle) |
| 302 | local-declaration | 지역 변수를 선언합니다: var observedOther = samples.Where(s => s.Angle != best.Angle).MinBy(s => Math.Abs(s.Angle - best.Angle)); |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: observedOther = samples.Where(s => s.Angle != best.Angle).MinBy(s => Math.Abs(s.Angle - best.Angle)) |
| 303 | assignment | 값을 대상에 대입합니다: step *= 2 |
| 303 | variable-initializer | 변수의 초기값을 지정합니다: step = 10.0 |
| 303 | for | 초기화·조건·증감이 있는 반복입니다: for (var step = 10.0; step <= 640; step *= 2) |
| 304 | foreach | 컬렉션 요소를 순회합니다: foreach (var raw in new[] { best.Angle + step, best.Angle - step }) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(raw, 0, 360) |
| 312 | local-declaration | 지역 변수를 선언합니다: var candidate = Math.Clamp(raw, 0, 360); |
| 312 | variable-initializer | 변수의 초기값을 지정합니다: candidate = Math.Clamp(raw, 0, 360) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.All(s => Math.Abs(s.Angle - candidate) > 0.000001) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(s.Angle - candidate) |
| 313 | if | 조건에 따라 분기합니다: if (samples.All(s => Math.Abs(s.Angle - candidate) > 0.000001)) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Decision("PROBE", best, other ?? observedOther, raw, candidate, raw - best.Angle, other is null ? "유효한 실측 기울기 부족; 미측정 인접 각도 탐색" : "기울기 예측 후보가 이미 측정됨; 미측정 인접 각도 탐색") |
| 314 | return | 호출자에게 값 또는 제어를 반환합니다: return Decision("PROBE", best, other ?? observedOther, raw, candidate, raw - best.Angle, other is null ? "유효한 실측 기울기 부족; 미측정 인접 각도 탐색" : "기울기 예측 후보가 이미 측정됨; 미측정 인접 각도 탐색"); |
| 315 | conditional-expression | 조건에 따라 결과식을 선택합니다: other is null ? "유효한 실측 기울기 부족; 미측정 인접 각도 탐색" : "기울기 예측 후보가 이미 측정됨; 미측정 인접 각도 탐색" |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Decision("NO_NEW_ANGLE", best, other ?? observedOther, best.Angle, best.Angle, null, "새 탐색 각도가 없어 최선 실측 각도 유지") |
| 317 | return | 호출자에게 값 또는 제어를 반환합니다: return Decision("NO_NEW_ANGLE", best, other ?? observedOther, best.Angle, best.Angle, null, "새 탐색 각도가 없어 최선 실측 각도 유지"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["NextDecision"]
 N0["L283 if"]
 M -->|포함| N0
 N1["L290 if"]
 M -->|포함| N1
 N2["L295 if"]
 N1 -->|포함| N2
 N3["L303 for"]
 M -->|포함| N3
 N4["L304 foreach"]
 N3 -->|포함| N4
 N5["L313 if"]
 N4 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Reference` · L275–275

[Drilling.Common/Interface/CPowerMeasureService.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L275-L275)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sample | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L278-L278) | Reference | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:278–278](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L278-L278) | Reference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 275 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE.ST_POWER_MEASURE_REFERENCE(int?, double, double) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:7 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(sample.Attempt, sample.Angle, sample.Power) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Decision` · L276–280

[Drilling.Common/Interface/CPowerMeasureService.cs:276–280](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L276-L280)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION Decision(string, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, double, double, double?, string) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| method | string | None | False /  |
| first | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE | None | False /  |
| second | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? | None | False /  |
| raw | double | None | False /  |
| next | double | None | False /  |
| step | double? | None | False /  |
| detail | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:286–286](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L286-L286) | Decision | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L296-L296) | Decision | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:314–315](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L314-L315) | Decision | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L317-L317) | Decision | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 278 | Reference | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE) · Drilling.Common/Interface/CPowerMeasureService.cs:275 |
| 278 | Reference | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE) · Drilling.Common/Interface/CPowerMeasureService.cs:275 |
| 279 | new | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.ST_POWER_CORRECTION_DECISION(string, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?, double?, double, double, double, double?, string) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:10 |
| 279 | CPowerMeasureEvidence.Slope | resolved | double? Drilling.Common.Interface.CPowerMeasureEvidence.Slope(Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:47 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reference(first) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reference(second) |
| 278 | conditional-expression | 조건에 따라 결과식을 선택합니다: second is null ? null : Reference(second) |
| 278 | local-declaration | 지역 변수를 선언합니다: var a = Reference(first); |
| 278 | local-declaration | 지역 변수를 선언합니다: var b = second is null ? null : Reference(second); |
| 278 | variable-initializer | 변수의 초기값을 지정합니다: a = Reference(first) |
| 278 | variable-initializer | 변수의 초기값을 지정합니다: b = second is null ? null : Reference(second) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(method, a, b, CPowerMeasureEvidence.Slope(a, b), raw, next, current, step, detail) |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureEvidence.Slope(a, b) |
| 279 | return | 호출자에게 값 또는 제어를 반환합니다: return new(method, a, b, CPowerMeasureEvidence.Slope(a, b), raw, next, current, step, detail); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_started` · L322–322

[Drilling.Common/Interface/CPowerMeasureService.cs:322–322](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L322-L322)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Interface.CPowerMeasureService.TraceContext._started |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:18267:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 322 | System.Diagnostics.Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Stopwatch.GetTimestamp() |
| 322 | variable-initializer | 변수의 초기값을 지정합니다: _started = System.Diagnostics.Stopwatch.GetTimestamp() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sequence` · L323–323

[Drilling.Common/Interface/CPowerMeasureService.cs:323–323](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L323-L323)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.Common.Interface.CPowerMeasureService.TraceContext._sequence |
| 접근/수식자 | Private / private |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:18267:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Sink` · L324–324

[Drilling.Common/Interface/CPowerMeasureService.cs:324–324](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L324-L324)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>? Drilling.Common.Interface.CPowerMeasureService.TraceContext.Sink |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:18267:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Create` · L325–328

[Drilling.Common/Interface/CPowerMeasureService.cs:325–328](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L325-L328)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE Drilling.Common.Interface.CPowerMeasureService.TraceContext.Create(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int, string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:18267:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| attempt | int | None | False /  |
| name | string | None | False /  |
| detail | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L264-L264) | evidence.Create | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 326 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ST_POWER_MEASURE_TRACE(string, long, System.DateTimeOffset, double, string, int, int, int, string, double, double, string) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:23 |
| 326 | Interlocked.Increment | resolved | long System.Threading.Interlocked.Increment(ref long) |
| 327 | System.Diagnostics.Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.Increment(ref _sequence) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(runId, Interlocked.Increment(ref _sequence), DateTimeOffset.UtcNow, System.Diagnostics.Stopwatch.GetElapsedTime(_started).TotalMilliseconds, origin, target.HeadNo, target.PowerMeterNo, attempt, name, target.TargetPow… |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Stopwatch.GetElapsedTime(_started) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Update` · L331–335

[Drilling.Common/Interface/CPowerMeasureService.cs:331–335](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L331-L335)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureService.Update(int, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:142:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| update | System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L127-L127) | Update | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:146–146](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L146-L146) | Update | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:183–183](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L183-L183) | Update | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:238–238](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L238-L238) | Update | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L250-L250) | Update | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L258-L258) | Update | False |
| [Drilling.Common/Interface/CPowerMeasureService.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L266-L266) | Update | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 334 | update | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.ST_POWER_MEASURE_HEAD System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.Invoke(Drilling.Common.Interface.ST_POWER_MEASURE_HEAD) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 333 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 334 | assignment | 값을 대상에 대입합니다: _heads[headNo] = update(_heads[headNo]) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: update(_heads[headNo]) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Update"]
 N0["L333 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ToleranceW` · L341–341

[Drilling.Common/Interface/CPowerMeasureService.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L341-L341)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ToleranceW |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ToleranceW` · L341–341

[Drilling.Common/Interface/CPowerMeasureService.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L341-L341)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ToleranceW.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_ToleranceW` · L341–341

[Drilling.Common/Interface/CPowerMeasureService.cs:341–341](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L341-L341)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ToleranceW.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaximumAttempts` · L342–342

[Drilling.Common/Interface/CPowerMeasureService.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L342-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaximumAttempts |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MaximumAttempts` · L342–342

[Drilling.Common/Interface/CPowerMeasureService.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L342-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int? Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaximumAttempts.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MaximumAttempts` · L342–342

[Drilling.Common/Interface/CPowerMeasureService.cs:342–342](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L342-L342)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaximumAttempts.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CoolingTimeMs` · L343–343

[Drilling.Common/Interface/CPowerMeasureService.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L343-L343)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.CoolingTimeMs |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_CoolingTimeMs` · L343–343

[Drilling.Common/Interface/CPowerMeasureService.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L343-L343)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.CoolingTimeMs.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_CoolingTimeMs` · L343–343

[Drilling.Common/Interface/CPowerMeasureService.cs:343–343](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L343-L343)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.CoolingTimeMs.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Tolerance` · L344–349

[Drilling.Common/Interface/CPowerMeasureService.cs:344–349](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L344-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.Tolerance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 344 | switch-expression | 값별 결과식을 선택합니다: Mode switch { "ROUGH" => 0.05, "DETAIL" => 0.003, _ => 0.01 } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Tolerance"]
 N0["L344 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MaxAttempts` · L350–355

[Drilling.Common/Interface/CPowerMeasureService.cs:350–355](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L350-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.MaxAttempts |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:19385:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 350 | switch-expression | 값별 결과식을 선택합니다: Mode switch { "ROUGH" => 8, "DETAIL" => 18, _ => 12 } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MaxAttempts"]
 N0["L350 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Readings` · L360–360

[Drilling.Common/Interface/CPowerMeasureService.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L360-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double> Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.Readings |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 360 | Array.Empty<double> | resolved | double[] System.Array.Empty<double>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<double>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Readings` · L360–360

[Drilling.Common/Interface/CPowerMeasureService.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L360-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<double> Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.Readings.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Readings` · L360–360

[Drilling.Common/Interface/CPowerMeasureService.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L360-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.Readings.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<double> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MeasuredAtUtc` · L361–361

[Drilling.Common/Interface/CPowerMeasureService.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L361-L361)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MeasuredAtUtc |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MeasuredAtUtc` · L361–361

[Drilling.Common/Interface/CPowerMeasureService.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L361-L361)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MeasuredAtUtc.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MeasuredAtUtc` · L361–361

[Drilling.Common/Interface/CPowerMeasureService.cs:361–361](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L361-L361)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MeasuredAtUtc.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.DateTimeOffset? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RequestedAngle` · L362–362

[Drilling.Common/Interface/CPowerMeasureService.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L362-L362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.RequestedAngle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RequestedAngle` · L362–362

[Drilling.Common/Interface/CPowerMeasureService.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L362-L362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.RequestedAngle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RequestedAngle` · L362–362

[Drilling.Common/Interface/CPowerMeasureService.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L362-L362)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.RequestedAngle.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MoveRequested` · L363–363

[Drilling.Common/Interface/CPowerMeasureService.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L363-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MoveRequested |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MoveRequested` · L363–363

[Drilling.Common/Interface/CPowerMeasureService.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L363-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MoveRequested.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_MoveRequested` · L363–363

[Drilling.Common/Interface/CPowerMeasureService.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L363-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.MoveRequested.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20022:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `InitialAngle` · L367–367

[Drilling.Common/Interface/CPowerMeasureService.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.InitialAngle |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_InitialAngle` · L367–367

[Drilling.Common/Interface/CPowerMeasureService.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.InitialAngle.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_InitialAngle` · L367–367

[Drilling.Common/Interface/CPowerMeasureService.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.InitialAngle.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | double? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StartDetail` · L368–368

[Drilling.Common/Interface/CPowerMeasureService.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L368-L368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.StartDetail |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StartDetail` · L368–368

[Drilling.Common/Interface/CPowerMeasureService.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L368-L368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.StartDetail.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_StartDetail` · L368–368

[Drilling.Common/Interface/CPowerMeasureService.cs:368–368](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L368-L368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.StartDetail.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TableState` · L369–369

[Drilling.Common/Interface/CPowerMeasureService.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L369-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.TableState |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_TableState` · L369–369

[Drilling.Common/Interface/CPowerMeasureService.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L369-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.TableState.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_TableState` · L369–369

[Drilling.Common/Interface/CPowerMeasureService.cs:369–369](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L369-L369)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.TableState.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Trace` · L370–370

[Drilling.Common/Interface/CPowerMeasureService.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L370-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.Trace |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 370 | Array.Empty<ST_POWER_MEASURE_TRACE> | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE[] System.Array.Empty<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.Empty<ST_POWER_MEASURE_TRACE>() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Trace` · L370–370

[Drilling.Common/Interface/CPowerMeasureService.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L370-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.Trace.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Trace` · L370–370

[Drilling.Common/Interface/CPowerMeasureService.cs:370–370](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L370-L370)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.Trace.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20408:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Origin` · L375–375

[Drilling.Common/Interface/CPowerMeasureService.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L375-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.Origin |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20891:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Origin` · L375–375

[Drilling.Common/Interface/CPowerMeasureService.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L375-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.Origin.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20891:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Origin` · L375–375

[Drilling.Common/Interface/CPowerMeasureService.cs:375–375](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L375-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.Origin.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20891:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RunId` · L376–376

[Drilling.Common/Interface/CPowerMeasureService.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L376-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.RunId |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20891:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RunId` · L376–376

[Drilling.Common/Interface/CPowerMeasureService.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L376-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.RunId.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20891:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_RunId` · L376–376

[Drilling.Common/Interface/CPowerMeasureService.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L376-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.RunId.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:20891:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckStageReady` · L381–381

[Drilling.Common/Interface/CPowerMeasureService.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L381-L381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.CheckStageReady(System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L70-L70) | session.CheckStageReady | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Prepare` · L382–382

[Drilling.Common/Interface/CPowerMeasureService.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L382-L382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.Prepare(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:122–122](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L122-L122) | session.Prepare | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAttenuatorPosition` · L384–384

[Drilling.Common/Interface/CPowerMeasureService.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L384-L384)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.IPowerMeasureSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L124-L124) | session.GetAttenuatorPosition | True |
| [Drilling.Common/Interface/CPowerMeasureService.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L142-L142) | session.GetAttenuatorPosition | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveAttenuator` · L385–385

[Drilling.Common/Interface/CPowerMeasureService.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L385-L385)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.MoveAttenuator(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| angle | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L141-L141) | session.MoveAttenuator | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginMeasurement` · L386–386

[Drilling.Common/Interface/CPowerMeasureService.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L386-L386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.BeginMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L149-L149) | session.BeginMeasurement | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EndMeasurement` · L387–387

[Drilling.Common/Interface/CPowerMeasureService.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L387-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:168–168](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L168-L168) | session.EndMeasurement | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadPower` · L388–388

[Drilling.Common/Interface/CPowerMeasureService.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L388-L388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.IPowerMeasureSession.ReadPower(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L158-L158) | session.ReadPower | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finish` · L389–389

[Drilling.Common/Interface/CPowerMeasureService.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L389-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.IPowerMeasureSession.Finish(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:21250:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureService.cs:217–217](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L217-L217) | session.Finish | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_angles` · L395–395

[Drilling.Common/Interface/CPowerMeasureService.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L395-L395)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Concurrent.ConcurrentDictionary<int, double> Drilling.Common.Interface.CPowerMeasureSimulationSession._angles |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Concurrent.ConcurrentDictionary<int, double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 395 | new | resolved | System.Collections.Concurrent.ConcurrentDictionary<int, double>.ConcurrentDictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 395 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 395 | variable-initializer | 변수의 초기값을 지정합니다: _angles = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckStageReady` · L396–396

[Drilling.Common/Interface/CPowerMeasureService.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L396-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.CheckStageReady(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 396 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 396 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(10, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginMeasurement` · L397–397

[Drilling.Common/Interface/CPowerMeasureService.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L397-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.BeginMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EndMeasurement` · L398–398

[Drilling.Common/Interface/CPowerMeasureService.cs:398–398](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L398-L398)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Prepare` · L399–399

[Drilling.Common/Interface/CPowerMeasureService.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L399-L399)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.Prepare(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 399 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(150, token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAttenuatorPosition` · L400–404

[Drilling.Common/Interface/CPowerMeasureService.cs:400–404](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L400-L404)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureSimulationSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 402 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 403 | Task.FromResult | resolved | System.Threading.Tasks.Task<double> System.Threading.Tasks.Task.FromResult<double>(double) |
| 403 | _angles.GetOrAdd | resolved | double System.Collections.Concurrent.ConcurrentDictionary<int, double>.GetOrAdd(int, double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(_angles.GetOrAdd(target.HeadNo, 55.0)) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _angles.GetOrAdd(target.HeadNo, 55.0) |
| 403 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(_angles.GetOrAdd(target.HeadNo, 55.0)); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveAttenuator` · L406–410

[Drilling.Common/Interface/CPowerMeasureService.cs:406–410](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L406-L410)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.MoveAttenuator(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| angle | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 408 | Task.Delay(220, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 408 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 408 | await | 비동기 완료를 기다립니다: await Task.Delay(220, token).ConfigureAwait(false) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(220, token).ConfigureAwait(false) |
| 408 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(220, token) |
| 409 | assignment | 값을 대상에 대입합니다: _angles[target.HeadNo] = angle |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadPower` · L412–416

[Drilling.Common/Interface/CPowerMeasureService.cs:412–416](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L412-L416)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureSimulationSession.ReadPower(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 414 | Task.Delay(100, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 414 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 414 | await | 비동기 완료를 기다립니다: await Task.Delay(100, token).ConfigureAwait(false) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(100, token).ConfigureAwait(false) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(100, token) |
| 415 | return | 호출자에게 값 또는 제어를 반환합니다: return _angles[target.HeadNo] / 360 * (3.0 + target.HeadNo * 0.12); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finish` · L418–418

[Drilling.Common/Interface/CPowerMeasureService.cs:418–418](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L418-L418)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureSimulationSession.Finish(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:22133:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Kind` · L423–423

[Drilling.Common/Interface/CPowerMeasureService.cs:423–423](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L423-L423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.Kind |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Kind` · L423–423

[Drilling.Common/Interface/CPowerMeasureService.cs:423–423](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L423-L423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.Kind.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Kind` · L423–423

[Drilling.Common/Interface/CPowerMeasureService.cs:423–423](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L423-L423)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.Kind.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SourcePath` · L424–424

[Drilling.Common/Interface/CPowerMeasureService.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L424-L424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.SourcePath |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SourcePath` · L424–424

[Drilling.Common/Interface/CPowerMeasureService.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L424-L424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.ST_POWER_MEASURE_START.SourcePath.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_SourcePath` · L424–424

[Drilling.Common/Interface/CPowerMeasureService.cs:424–424](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L424-L424)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.SourcePath.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Reference1` · L425–425

[Drilling.Common/Interface/CPowerMeasureService.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L425-L425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference1 |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Reference1` · L425–425

[Drilling.Common/Interface/CPowerMeasureService.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L425-L425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference1.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Reference1` · L425–425

[Drilling.Common/Interface/CPowerMeasureService.cs:425–425](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L425-L425)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference1.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Reference2` · L426–426

[Drilling.Common/Interface/CPowerMeasureService.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L426-L426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference2 |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Reference2` · L426–426

[Drilling.Common/Interface/CPowerMeasureService.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L426-L426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference2.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### InitAccessorDeclaration `set_Reference2` · L426–426

[Drilling.Common/Interface/CPowerMeasureService.cs:426–426](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L426-L426)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.ST_POWER_MEASURE_START.Reference2.init |
| 접근/수식자 | Public / init |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SlopeWPerDegree` · L427–427

[Drilling.Common/Interface/CPowerMeasureService.cs:427–427](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L427-L427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.Common.Interface.ST_POWER_MEASURE_START.SlopeWPerDegree |
| 접근/수식자 | Public / public |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:23606:RecordDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 427 | CPowerMeasureEvidence.Slope | resolved | double? Drilling.Common.Interface.CPowerMeasureEvidence.Slope(Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:47 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 427 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureEvidence.Slope(Reference1, Reference2) |
| 427 | conditional-expression | 조건에 따라 결과식을 선택합니다: Reference1 is null ? null : CPowerMeasureEvidence.Slope(Reference1, Reference2) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindStart` · L432–432

[Drilling.Common/Interface/CPowerMeasureService.cs:432–432](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L432-L432)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.Common.Interface.IPowerMeasureTable.FindStart(int, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_START |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:24191:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| targetPower | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L249-L249) | tables(headNo, _session.IsSimulation(headNo)).FindStart | True |
| [Drilling.Common/Interface/CPowerMeasureService.cs:123–123](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L123-L123) | .FindStart | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveMeasurement` · L433–433

[Drilling.Common/Interface/CPowerMeasureService.cs:433–433](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L433-L433)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.IPowerMeasureTable.SaveMeasurement(int, double, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureService.cs:24191:InterfaceDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| angle | double | None | False /  |
| measuredPower | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureRun.cs#L250-L250) | tables(headNo, _session.IsSimulation(headNo)).SaveMeasurement | True |
| [Drilling.Common/Interface/CPowerMeasureService.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/543678f2c0c5632cfffefca3a42214eb50f93a8c/Drilling.Common/Interface/CPowerMeasureService.cs#L237-L237) | table.SaveMeasurement | True |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Interface/CPowerMeasureService.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
