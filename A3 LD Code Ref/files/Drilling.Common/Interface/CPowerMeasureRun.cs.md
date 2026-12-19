# Drilling.Common/Interface/CPowerMeasureRun.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 81caa671767a7f4dd5e8b3737b730a0d88175f4953e8061001a7c17b5c921744 |
| 파일 분류 | code |
| 원본 크기/행 | 34,004 bytes / 520 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs) |

## 파일의 역할과 읽는 순서

외부 통신과 장치 인터페이스를 연결합니다. 요청 생성·전송·수신·장치 실행을 같은 의미로 합치지 않습니다.

![파일 관계도](../../../diagrams/files/a353b03f0e61269ab656.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CPowerMeasureRun | ClassDeclaration | 9–251 | CPowerMeasureRun: IAsyncDisposable, IPowerMeasureTable |
| CPowerMeasureDeviceSession | ClassDeclaration | 253–520 | CPowerMeasureDeviceSession: IPowerMeasureSession, IAsyncDisposable |
| Route | RecordDeclaration | 255–255 | Route |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _session | FieldDeclaration | L14–14 | Drilling.Common.Interface.CPowerMeasureDeviceSession Drilling.Common.Interface.CPowerMeasureRun._session |
| _started | FieldDeclaration | L15–15 | System.DateTimeOffset Drilling.Common.Interface.CPowerMeasureRun._started |
| _runId | FieldDeclaration | L16–16 | string Drilling.Common.Interface.CPowerMeasureRun._runId |
| _gate | FieldDeclaration | L17–17 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CPowerMeasureRun._gate |
| _prepared | FieldDeclaration | L18–18 | bool Drilling.Common.Interface.CPowerMeasureRun._prepared |
| _measured | FieldDeclaration | L18–18 | bool Drilling.Common.Interface.CPowerMeasureRun._measured |
| _saved | FieldDeclaration | L18–18 | bool Drilling.Common.Interface.CPowerMeasureRun._saved |
| _reported | FieldDeclaration | L18–18 | bool Drilling.Common.Interface.CPowerMeasureRun._reported |
| _released | FieldDeclaration | L18–18 | bool Drilling.Common.Interface.CPowerMeasureRun._released |
| _result | FieldDeclaration | L19–19 | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT? Drilling.Common.Interface.CPowerMeasureRun._result |
| _lifecycle | FieldDeclaration | L20–20 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE> Drilling.Common.Interface.CPowerMeasureRun._lifecycle |
| _logErrors | FieldDeclaration | L21–21 | System.Collections.Generic.List<string> Drilling.Common.Interface.CPowerMeasureRun._logErrors |
| _measurementFinished | FieldDeclaration | L22–22 | System.DateTimeOffset? Drilling.Common.Interface.CPowerMeasureRun._measurementFinished |
| _summaryAttempted | FieldDeclaration | L23–23 | bool Drilling.Common.Interface.CPowerMeasureRun._summaryAttempted |
| ExecutionMode | PropertyDeclaration | L24–24 | string Drilling.Common.Interface.CPowerMeasureRun.ExecutionMode |
| Trigger | PropertyDeclaration | L25–25 | string Drilling.Common.Interface.CPowerMeasureRun.Trigger |
| _evidenceWriter | FieldDeclaration | L26–26 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter? Drilling.Common.Interface.CPowerMeasureRun._evidenceWriter |
| EvidenceWriter | PropertyDeclaration | L27–27 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter Drilling.Common.Interface.CPowerMeasureRun.EvidenceWriter |
| LiveEvidenceDropped | PropertyDeclaration | L28–28 | int Drilling.Common.Interface.CPowerMeasureRun.LiveEvidenceDropped |
| LiveEvidenceSinkFailures | PropertyDeclaration | L29–29 | int Drilling.Common.Interface.CPowerMeasureRun.LiveEvidenceSinkFailures |
| LiveEvidenceDrainTimedOut | PropertyDeclaration | L30–30 | bool Drilling.Common.Interface.CPowerMeasureRun.LiveEvidenceDrainTimedOut |
| AutoTargets | MethodDeclaration | L31–46 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> Drilling.Common.Interface.CPowerMeasureRun.AutoTargets(Drilling.Common.Managers.CSettingManager) |
| Number | MethodDeclaration | L47–52 | double Drilling.Common.Interface.CPowerMeasureRun.Number(Drilling.Common.Managers.CSettingManager, string, double) |
| Integer | MethodDeclaration | L53–57 | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) |
| Prepare | MethodDeclaration | L58–72 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Prepare(System.Threading.CancellationToken) |
| Measure | MethodDeclaration | L73–129 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Measure(System.Threading.CancellationToken) |
| Save | MethodDeclaration | L130–148 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Save(System.Threading.CancellationToken) |
| Execute | MethodDeclaration | L149–160 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Execute(System.Threading.CancellationToken) |
| DisposeAsync | MethodDeclaration | L161–203 | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureRun.DisposeAsync() |
| ReportCsv | MethodDeclaration | L205–221 | void Drilling.Common.Interface.CPowerMeasureRun.ReportCsv() |
| CreateReport | MethodDeclaration | L223–233 | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT Drilling.Common.Interface.CPowerMeasureRun.CreateReport() |
| Log | MethodDeclaration | L235–240 | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) |
| WriteState | MethodDeclaration | L242–242 | void Drilling.Common.Interface.CPowerMeasureRun.WriteState(string, string) |
| LogEvidence | MethodDeclaration | L243–248 | void Drilling.Common.Interface.CPowerMeasureRun.LogEvidence(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |
| FindStart | MethodDeclaration | L249–249 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.Common.Interface.CPowerMeasureRun.FindStart(int, double, System.Threading.CancellationToken) |
| SaveMeasurement | MethodDeclaration | L250–250 | void Drilling.Common.Interface.CPowerMeasureRun.SaveMeasurement(int, double, double, System.Threading.CancellationToken) |
| _routes | FieldDeclaration | L256–256 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPowerMeasureDeviceSession.Route> Drilling.Common.Interface.CPowerMeasureDeviceSession._routes |
| _attenuators | FieldDeclaration | L257–257 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAttenuatorPositioningService> Drilling.Common.Interface.CPowerMeasureDeviceSession._attenuators |
| _emissionGate | FieldDeclaration | L258–258 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CPowerMeasureDeviceSession._emissionGate |
| _emitting | FieldDeclaration | L259–259 | System.Collections.Concurrent.ConcurrentDictionary<int, byte> Drilling.Common.Interface.CPowerMeasureDeviceSession._emitting |
| _flagMayBeOn | FieldDeclaration | L260–260 | bool Drilling.Common.Interface.CPowerMeasureDeviceSession._flagMayBeOn |
| _stage | FieldDeclaration | L261–261 | Drilling.Common.Station.CStageReviewSequences.Session? Drilling.Common.Interface.CPowerMeasureDeviceSession._stage |
| _stageDevice | FieldDeclaration | L262–262 | int Drilling.Common.Interface.CPowerMeasureDeviceSession._stageDevice |
| StageTolerance | PropertyDeclaration | L263–263 | double Drilling.Common.Interface.CPowerMeasureDeviceSession.StageTolerance |
| TimeoutMs | PropertyDeclaration | L264–264 | int Drilling.Common.Interface.CPowerMeasureDeviceSession.TimeoutMs |
| Interfaces | PropertyDeclaration | L265–265 | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Interface.CPowerMeasureDeviceSession.Interfaces |
| Automation | PropertyDeclaration | L266–266 | Drilling.Common.Automation.CAutomationManager Drilling.Common.Interface.CPowerMeasureDeviceSession.Automation |
| StageFeedbackIds | FieldDeclaration | L267–267 | string[] Drilling.Common.Interface.CPowerMeasureDeviceSession.StageFeedbackIds |
| Sim | MethodDeclaration | L268–268 | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.Sim(Drilling.Common.Interface.EN_EQP_MODULE, int) |
| IsSimulation | MethodDeclaration | L269–269 | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.IsSimulation(int) |
| Connected | MethodDeclaration | L270–274 | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) |
| StageSnapshot | MethodDeclaration | L275–290 | (System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Values, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Map) Drilling.Common.Interface.CPowerMeasureDeviceSession.StageSnapshot() |
| StageEvidence | MethodDeclaration | L291–306 | string Drilling.Common.Interface.CPowerMeasureDeviceSession.StageEvidence(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>?) |
| EnsureStageReady | MethodDeclaration | L308–319 | void Drilling.Common.Interface.CPowerMeasureDeviceSession.EnsureStageReady() |
| CheckStageReady | MethodDeclaration | L320–339 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) |
| MaintainStageFeedback | MethodDeclaration | L340–347 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.MaintainStageFeedback(System.Threading.CancellationToken) |
| PrepareAll | MethodDeclaration | L348–410 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.PrepareAll(System.Threading.CancellationToken) |
| WaitLaserReady | MethodDeclaration | L411–427 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.WaitLaserReady(int, System.Threading.CancellationToken) |
| Prepare | MethodDeclaration | L428–428 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.Prepare(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| GetAttenuatorPosition | MethodDeclaration | L429–444 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureDeviceSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| MoveAttenuator | MethodDeclaration | L445–452 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.MoveAttenuator(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, double, System.Threading.CancellationToken) |
| BeginMeasurement | MethodDeclaration | L453–471 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.BeginMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| EndMeasurement | MethodDeclaration | L472–490 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| ReadPower | MethodDeclaration | L491–501 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureDeviceSession.ReadPower(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| Finish | MethodDeclaration | L502–513 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.Finish(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| DisposeAsync | MethodDeclaration | L514–519 | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureDeviceSession.DisposeAsync() |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_session` · L14–14

[Drilling.Common/Interface/CPowerMeasureRun.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CPowerMeasureDeviceSession Drilling.Common.Interface.CPowerMeasureRun._session |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Interface.CPowerMeasureDeviceSession |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 14 | new | resolved | Drilling.Common.Interface.CPowerMeasureDeviceSession.CPowerMeasureDeviceSession(Drilling.Common.Managers.CManager, Drilling.Common.Managers.ST_RECIPE_DEFINITION, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>) · Drilling.Common/Interface/CPowerMeasureRun.cs:253 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(manager, recipe, targets) |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: _session = new(manager, recipe, targets) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_started` · L15–15

[Drilling.Common/Interface/CPowerMeasureRun.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.Common.Interface.CPowerMeasureRun._started |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: _started = DateTimeOffset.Now |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_runId` · L16–16

[Drilling.Common/Interface/CPowerMeasureRun.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureRun._runId |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 16 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: _runId = Guid.NewGuid().ToString("N") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_gate` · L17–17

[Drilling.Common/Interface/CPowerMeasureRun.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CPowerMeasureRun._gate |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: _gate = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_prepared` · L18–18

[Drilling.Common/Interface/CPowerMeasureRun.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureRun._prepared |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measured` · L18–18

[Drilling.Common/Interface/CPowerMeasureRun.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureRun._measured |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_saved` · L18–18

[Drilling.Common/Interface/CPowerMeasureRun.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureRun._saved |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reported` · L18–18

[Drilling.Common/Interface/CPowerMeasureRun.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureRun._reported |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_released` · L18–18

[Drilling.Common/Interface/CPowerMeasureRun.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureRun._released |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_result` · L19–19

[Drilling.Common/Interface/CPowerMeasureRun.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT? Drilling.Common.Interface.CPowerMeasureRun._result |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lifecycle` · L20–20

[Drilling.Common/Interface/CPowerMeasureRun.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE> Drilling.Common.Interface.CPowerMeasureRun._lifecycle |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: _lifecycle = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_logErrors` · L21–21

[Drilling.Common/Interface/CPowerMeasureRun.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<string> Drilling.Common.Interface.CPowerMeasureRun._logErrors |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<string> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: _logErrors = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementFinished` · L22–22

[Drilling.Common/Interface/CPowerMeasureRun.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset? Drilling.Common.Interface.CPowerMeasureRun._measurementFinished |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.DateTimeOffset? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_summaryAttempted` · L23–23

[Drilling.Common/Interface/CPowerMeasureRun.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureRun._summaryAttempted |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ExecutionMode` · L24–24

[Drilling.Common/Interface/CPowerMeasureRun.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureRun.ExecutionMode |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | conditional-expression | 조건에 따라 결과식을 선택합니다: automatic ? "AUTO" : "MANUAL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Trigger` · L25–25

[Drilling.Common/Interface/CPowerMeasureRun.cs:25–25](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L25-L25)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureRun.Trigger |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 25 | conditional-expression | 조건에 따라 결과식을 선택합니다: automatic ? "STAGE_TPM" : "MANUAL_POWER_PANEL" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_evidenceWriter` · L26–26

[Drilling.Common/Interface/CPowerMeasureRun.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter? Drilling.Common.Interface.CPowerMeasureRun._evidenceWriter |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `EvidenceWriter` · L27–27

[Drilling.Common/Interface/CPowerMeasureRun.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter Drilling.Common.Interface.CPowerMeasureRun.EvidenceWriter |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.CPowerMeasureEvidenceWriter |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | new | resolved | Drilling.Common.Interface.CPowerMeasureEvidenceWriter.CPowerMeasureEvidenceWriter(System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>, int, System.Action<string, string>?) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:113 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | assignment | 값을 대상에 대입합니다: _evidenceWriter ??= new(LogEvidence, stateSink: WriteState) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(LogEvidence, stateSink: WriteState) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LiveEvidenceDropped` · L28–28

[Drilling.Common/Interface/CPowerMeasureRun.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureRun.LiveEvidenceDropped |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LiveEvidenceSinkFailures` · L29–29

[Drilling.Common/Interface/CPowerMeasureRun.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureRun.LiveEvidenceSinkFailures |
| 접근/수식자 | Public / public |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LiveEvidenceDrainTimedOut` · L30–30

[Drilling.Common/Interface/CPowerMeasureRun.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureRun.LiveEvidenceDrainTimedOut |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `AutoTargets` · L31–46

[Drilling.Common/Interface/CPowerMeasureRun.cs:31–46](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L31-L46)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> Drilling.Common.Interface.CPowerMeasureRun.AutoTargets(Drilling.Common.Managers.CSettingManager) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | Drilling.Common.Managers.CSettingManager | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CRootView.cs:3296–3296](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L3296-L3296) | CPowerMeasureRun.AutoTargets | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | Enumerable.Range(1, 8).Select(head => { var toleranceKey = $"H{head:00}_TPM_TOLERANCE_W"; var attemptsKey = $"H{head:00}_TPM_MAX_ATTEMPTS"; // Older Setting documents use the common keys. Read that fallback only when a Head key is absent. var tolerance = string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, toleranceKey)) ? Number(sett… | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.ToArray<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>() |
| 31 | Enumerable.Range(1, 8).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>(System.Func<int, Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>) |
| 31 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 36 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 36 | settings.GetValue | candidate | OverloadResolutionFailure |
| 37 | Number | resolved | double Drilling.Common.Interface.CPowerMeasureRun.Number(Drilling.Common.Managers.CSettingManager, string, double) · Drilling.Common/Interface/CPowerMeasureRun.cs:47 |
| 37 | Number | resolved | double Drilling.Common.Interface.CPowerMeasureRun.Number(Drilling.Common.Managers.CSettingManager, string, double) · Drilling.Common/Interface/CPowerMeasureRun.cs:47 |
| 38 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 38 | settings.GetValue | candidate | OverloadResolutionFailure |
| 39 | Integer | resolved | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:53 |
| 39 | Integer | resolved | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:53 |
| 40 | new ST_POWER_MEASURE_TARGET | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET.ST_POWER_MEASURE_TARGET(int, int, double, Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS) · Drilling.Common/Interface/CPowerMeasureService.cs:338 |
| 40 | Number | resolved | double Drilling.Common.Interface.CPowerMeasureRun.Number(Drilling.Common.Managers.CSettingManager, string, double) · Drilling.Common/Interface/CPowerMeasureRun.cs:47 |
| 41 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ST_POWER_MEASURE_OPTIONS(string, int, int, int) · Drilling.Common/Interface/CPowerMeasureService.cs:339 |
| 41 | Integer | resolved | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:53 |
| 41 | Integer | resolved | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:53 |
| 41 | Integer | resolved | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:53 |
| 44 | Integer | resolved | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:53 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(head => { var toleranceKey = $"H{head:00}_TPM_TOLERANCE_W"; var attemptsKey = $"H{head:00}_TPM_MAX_ATTEMPTS"; // Older Setting documents use the common keys. Read that fallback only when a H… |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(1, 8).Select(head => { var toleranceKey = $"H{head:00}_TPM_TOLERANCE_W"; var attemptsKey = $"H{head:00}_TPM_MAX_ATTEMPTS"; // Older Setting documents use the common keys. Read that fallback only when a H… |
| 33 | local-declaration | 지역 변수를 선언합니다: var toleranceKey = $"H{head:00}_TPM_TOLERANCE_W"; |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: toleranceKey = $"H{head:00}_TPM_TOLERANCE_W" |
| 34 | local-declaration | 지역 변수를 선언합니다: var attemptsKey = $"H{head:00}_TPM_MAX_ATTEMPTS"; |
| 34 | variable-initializer | 변수의 초기값을 지정합니다: attemptsKey = $"H{head:00}_TPM_MAX_ATTEMPTS" |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, toleranceKey)) |
| 36 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.GetValue(EN_SETTING_TAB.Option, toleranceKey) |
| 36 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, toleranceKey)) ? Number(settings, "TPM_TOLERANCE_W", .01) : Number(settings, toleranceKey, .01) |
| 36 | local-declaration | 지역 변수를 선언합니다: var tolerance = string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, toleranceKey)) ? Number(settings, "TPM_TOLERANCE_W", .01) : Number(settings, toleranceKey, .01); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: tolerance = string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, toleranceKey)) ? Number(settings, "TPM_TOLERANCE_W", .01) : Number(settings, toleranceKey, .01) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(settings, "TPM_TOLERANCE_W", .01) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(settings, toleranceKey, .01) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, attemptsKey)) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.GetValue(EN_SETTING_TAB.Option, attemptsKey) |
| 38 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, attemptsKey)) ? Integer(settings, "TPM_MAX_ATTEMPTS", 12) : Integer(settings, attemptsKey, 12) |
| 38 | local-declaration | 지역 변수를 선언합니다: var attempts = string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, attemptsKey)) ? Integer(settings, "TPM_MAX_ATTEMPTS", 12) : Integer(settings, attemptsKey, 12); |
| 38 | variable-initializer | 변수의 초기값을 지정합니다: attempts = string.IsNullOrWhiteSpace(settings.GetValue(EN_SETTING_TAB.Option, attemptsKey)) ? Integer(settings, "TPM_MAX_ATTEMPTS", 12) : Integer(settings, attemptsKey, 12) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Integer(settings, "TPM_MAX_ATTEMPTS", 12) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Integer(settings, attemptsKey, 12) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(settings, $"H{head:00}_TPM_TARGET_POWER_W", 1.2) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_POWER_MEASURE_TARGET(head, head - 1, Number(settings, $"H{head:00}_TPM_TARGET_POWER_W", 1.2), new("FINE", Integer(settings, $"H{head:00}_TPM_SETTLE_TIME_MS", 300), Integer(settings, $"H{head:00}_TPM_MEASURE_COUNT"… |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return new ST_POWER_MEASURE_TARGET(head, head - 1, Number(settings, $"H{head:00}_TPM_TARGET_POWER_W", 1.2), new("FINE", Integer(settings, $"H{head:00}_TPM_SETTLE_TIME_MS", 300), Integer(settings, $"H{head:00}_TPM_MEASURE_COUNT", 1 |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Integer(settings, $"H{head:00}_TPM_SETTLE_TIME_MS", 300) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Integer(settings, $"H{head:00}_TPM_MEASURE_COUNT", 1) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Integer(settings, $"H{head:00}_TPM_INTERVAL_MS", 100) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("FINE", Integer(settings, $"H{head:00}_TPM_SETTLE_TIME_MS", 300), Integer(settings, $"H{head:00}_TPM_MEASURE_COUNT", 1), Integer(settings, $"H{head:00}_TPM_INTERVAL_MS", 100)) { ToleranceW = tolerance, MaximumAttempt… |
| 43 | assignment | 값을 대상에 대입합니다: ToleranceW = tolerance |
| 43 | assignment | 값을 대상에 대입합니다: MaximumAttempts = attempts |
| 44 | assignment | 값을 대상에 대입합니다: CoolingTimeMs = Integer(settings, "TPM_COOLING_TIME_MS", 100) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Integer(settings, "TPM_COOLING_TIME_MS", 100) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Number` · L47–52

[Drilling.Common/Interface/CPowerMeasureRun.cs:47–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L47-L52)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPowerMeasureRun.Number(Drilling.Common.Managers.CSettingManager, string, double) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | Drilling.Common.Managers.CSettingManager | None | False /  |
| key | string | None | False /  |
| fallback | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L37-L37) | Number | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L37-L37) | Number | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L40-L40) | Number | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L55-L55) | Number | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L263-L263) | CPowerMeasureRun.Number | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 49 | settings.GetValue | candidate | OverloadResolutionFailure |
| 49 | fallback.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 50 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 50 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 51 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.GetValue(EN_SETTING_TAB.Option, key, fallback.ToString("R", CultureInfo.InvariantCulture)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fallback.ToString("R", CultureInfo.InvariantCulture) |
| 49 | local-declaration | 지역 변수를 선언합니다: var text = settings.GetValue(EN_SETTING_TAB.Option, key, fallback.ToString("R", CultureInfo.InvariantCulture)); |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: text = settings.GetValue(EN_SETTING_TAB.Option, key, fallback.ToString("R", CultureInfo.InvariantCulture)) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 50 | conditional-expression | 조건에 따라 결과식을 선택합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) && double.IsFinite(value) && value >= 0 ? value : throw new InvalidOperationException($"PowerMeter 설정 오류: {key}={text}") |
| 50 | return | 호출자에게 값 또는 제어를 반환합니다: return double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) && double.IsFinite(value) && value >= 0 ? value : throw new InvalidOperationException($"PowerMeter 설정 오류: {key}={text}"); |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"PowerMeter 설정 오류: {key}={text}") |
| 51 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"PowerMeter 설정 오류: {key}={text}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Integer` · L53–57

[Drilling.Common/Interface/CPowerMeasureRun.cs:53–57](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L53-L57)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| settings | Drilling.Common.Managers.CSettingManager | None | False /  |
| key | string | None | False /  |
| fallback | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L39-L39) | Integer | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:39–39](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L39-L39) | Integer | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L41-L41) | Integer | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L41-L41) | Integer | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:41–41](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L41-L41) | Integer | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L44-L44) | Integer | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L264-L264) | CPowerMeasureRun.Integer | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 55 | Number | resolved | double Drilling.Common.Interface.CPowerMeasureRun.Number(Drilling.Common.Managers.CSettingManager, string, double) · Drilling.Common/Interface/CPowerMeasureRun.cs:47 |
| 56 | Math.Truncate | resolved | double System.Math.Truncate(double) |
| 56 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Number(settings, key, fallback) |
| 55 | local-declaration | 지역 변수를 선언합니다: var value = Number(settings, key, fallback); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: value = Number(settings, key, fallback) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Truncate(value) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"정수 설정이 필요합니다: {key}") |
| 56 | conditional-expression | 조건에 따라 결과식을 선택합니다: value == Math.Truncate(value) && value <= int.MaxValue ? (int)value : throw new InvalidOperationException($"정수 설정이 필요합니다: {key}") |
| 56 | return | 호출자에게 값 또는 제어를 반환합니다: return value == Math.Truncate(value) && value <= int.MaxValue ? (int)value : throw new InvalidOperationException($"정수 설정이 필요합니다: {key}"); |
| 56 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"정수 설정이 필요합니다: {key}") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Prepare` · L58–72

[Drilling.Common/Interface/CPowerMeasureRun.cs:58–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L58-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Prepare(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L152-L152) | Prepare | False |
| [Drilling.UI/CRootView.cs:3298–3298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L3298-L3298) | run.Prepare | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 60 | _gate.WaitAsync(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 60 | _gate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 63 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 64 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 65 | CPowerMeasureService.ValidateTargets | resolved | void Drilling.Common.Interface.CPowerMeasureService.ValidateTargets(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>) · Drilling.Common/Interface/CPowerMeasureService.cs:19 |
| 66 | _session.PrepareAll(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 66 | _session.PrepareAll | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.PrepareAll(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:348 |
| 68 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 68 | string.Join | resolved | string string.Join<int>(char, System.Collections.Generic.IEnumerable<int>) |
| 68 | targets.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>) |
| 70 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 71 | _gate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 60 | await | 비동기 완료를 기다립니다: await _gate.WaitAsync(token).ConfigureAwait(false) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync(token).ConfigureAwait(false) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync(token) |
| 61 | try | 예외 처리 범위입니다: try |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("이미 준비되었거나 종료된 PowerMeasure입니다.") |
| 63 | if | 조건에 따라 분기합니다: if (_prepared &#124;&#124; _released) |
| 63 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("이미 준비되었거나 종료된 PowerMeasure입니다."); |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("PREPARE_REQUEST", "파워 보정 준비 요청") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureService.ValidateTargets(targets) |
| 66 | await | 비동기 완료를 기다립니다: await _session.PrepareAll(token).ConfigureAwait(false) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.PrepareAll(token).ConfigureAwait(false) |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.PrepareAll(token) |
| 67 | assignment | 값을 대상에 대입합니다: _prepared = true |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("PREPARED", $"Recipe={recipe.Id}; Heads={string.Join(',', targets.Select(t => t.HeadNo))}; Stage Y=0; CENTER(0,0)") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(',', targets.Select(t => t.HeadNo)) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(t => t.HeadNo) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log(error is OperationCanceledException ? "PREPARE_STOPPED" : "PREPARE_FAILED", error.Message) |
| 70 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 70 | conditional-expression | 조건에 따라 결과식을 선택합니다: error is OperationCanceledException ? "PREPARE_STOPPED" : "PREPARE_FAILED" |
| 70 | throw | 예외를 발생/전달합니다: throw; |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.Release() |
| 71 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Prepare"]
 N0["L61 try"]
 M -->|포함| N0
 N1["L63 if"]
 N0 -->|포함| N1
 N2["L70 catch"]
 N0 -->|포함| N2
 N3["L71 finally"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Measure` · L73–129

[Drilling.Common/Interface/CPowerMeasureRun.cs:73–129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L73-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Measure(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L152-L152) | Measure | False |
| [Drilling.UI/CRootView.cs:3299–3299](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L3299-L3299) | (run ?? throw new InvalidOperationException("TPM 준비가 필요합니다.")).Measure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | _gate.WaitAsync(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 75 | _gate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 78 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 79 | _session.CheckStageReady(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 79 | _session.CheckStageReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:320 |
| 80 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 82 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 84 | Task.Delay(100, guard.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 84 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 84 | _session.EnsureStageReady | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.EnsureStageReady() · Drilling.Common/Interface/CPowerMeasureRun.cs:308 |
| 86 | Interlocked.CompareExchange | resolved | System.Exception? System.Threading.Interlocked.CompareExchange<System.Exception?>(ref System.Exception?, System.Exception?, System.Exception?) |
| 86 | guard.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 90 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Func<System.Threading.Tasks.Task?>) |
| 92 | _session.MaintainStageFeedback(guard.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 92 | _session.MaintainStageFeedback | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.MaintainStageFeedback(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:340 |
| 94 | Interlocked.CompareExchange | resolved | System.Exception? System.Threading.Interlocked.CompareExchange<System.Exception?>(ref System.Exception?, System.Exception?, System.Exception?) |
| 94 | guard.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 100 | manager.PowerMeasure.Start | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureService.Start(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>, Drilling.Common.Interface.IPowerMeasureSession, Drilling.Common.Interface.IPowerMeasureTable?, System.Threading.CancellationToken, string, System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>?, string?) · Drilling.Common/Interface/CPowerMeasureService.cs:35 |
| 103 | operation.ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 111 | guard.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 111 | Task.WhenAll(watching, refreshing).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 111 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(params System.ReadOnlySpan<System.Threading.Tasks.Task>) |
| 114 | manager.PowerMeasure.GetSnapshot | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT Drilling.Common.Interface.CPowerMeasureService.GetSnapshot() · Drilling.Common/Interface/CPowerMeasureService.cs:13 |
| 116 | ReportCsv | resolved | void Drilling.Common.Interface.CPowerMeasureRun.ReportCsv() · Drilling.Common/Interface/CPowerMeasureRun.cs:205 |
| 120 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 121 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 122 | _result.Heads.Where(h => h.State != "OK").ToArray | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_HEAD[] System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.ToArray<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>() |
| 122 | _result.Heads.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.Where<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, bool>) |
| 123 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 123 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 123 | failed.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, string>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, string>) |
| 125 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 127 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 128 | _gate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | await | 비동기 완료를 기다립니다: await _gate.WaitAsync(token).ConfigureAwait(false) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync(token).ConfigureAwait(false) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync(token) |
| 76 | try | 예외 처리 범위입니다: try |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("PowerMeasure 준비 상태를 확인해 주세요.") |
| 78 | if | 조건에 따라 분기합니다: if (!_prepared &#124;&#124; _released &#124;&#124; _measured) |
| 78 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("PowerMeasure 준비 상태를 확인해 주세요."); |
| 79 | await | 비동기 완료를 기다립니다: await _session.CheckStageReady(token).ConfigureAwait(false) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.CheckStageReady(token).ConfigureAwait(false) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.CheckStageReady(token) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 80 | using-declaration | 정리할 자원을 선언합니다: using var guard = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 80 | variable-initializer | 변수의 초기값을 지정합니다: guard = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 81 | local-declaration | 지역 변수를 선언합니다: Exception? stageError = null; |
| 81 | variable-initializer | 변수의 초기값을 지정합니다: stageError = null |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { try { while (true) { await Task.Delay(100, guard.Token).ConfigureAwait(false); _session.EnsureStageReady(); } } catch (OperationCanceledException) when (guard.IsCancellationRequested) { } catch (Ex… |
| 82 | local-declaration | 지역 변수를 선언합니다: var watching = Task.Run(async () => { try { while (true) { await Task.Delay(100, guard.Token).ConfigureAwait(false); _session.EnsureStageReady(); } } catch (OperationCanceledException) when (guard.IsCancellationRequested) { } catc |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: watching = Task.Run(async () => { try { while (true) { await Task.Delay(100, guard.Token).ConfigureAwait(false); _session.EnsureStageReady(); } } catch (OperationCanceledException) when (guard.IsCancellationRequested) { } catch (E |
| 84 | await | 비동기 완료를 기다립니다: await Task.Delay(100, guard.Token).ConfigureAwait(false) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(100, guard.Token).ConfigureAwait(false) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(100, guard.Token) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.EnsureStageReady() |
| 84 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 84 | try | 예외 처리 범위입니다: try |
| 85 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (guard.IsCancellationRequested) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.CompareExchange(ref stageError, error, null) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: guard.Cancel() |
| 86 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(async () => { try { await _session.MaintainStageFeedback(guard.Token).ConfigureAwait(false); } catch (OperationCanceledException) when (guard.IsCancellationRequested) { } catch (Exception error) { Interlocked.Co… |
| 90 | local-declaration | 지역 변수를 선언합니다: var refreshing = Task.Run(async () => { try { await _session.MaintainStageFeedback(guard.Token).ConfigureAwait(false); } catch (OperationCanceledException) when (guard.IsCancellationRequested) { } catch (Exception error) { Interlo |
| 90 | variable-initializer | 변수의 초기값을 지정합니다: refreshing = Task.Run(async () => { try { await _session.MaintainStageFeedback(guard.Token).ConfigureAwait(false); } catch (OperationCanceledException) when (guard.IsCancellationRequested) { } catch (Exception error) { Interlocked |
| 92 | await | 비동기 완료를 기다립니다: await _session.MaintainStageFeedback(guard.Token).ConfigureAwait(false) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.MaintainStageFeedback(guard.Token).ConfigureAwait(false) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.MaintainStageFeedback(guard.Token) |
| 92 | try | 예외 처리 범위입니다: try |
| 93 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (guard.IsCancellationRequested) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interlocked.CompareExchange(ref stageError, error, null) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: guard.Cancel() |
| 94 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 96 | local-declaration | 지역 변수를 선언합니다: var started = false; |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: started = false |
| 97 | try | 예외 처리 범위입니다: try |
| 99 | local-declaration | 지역 변수를 선언합니다: var evidenceWriter = EvidenceWriter; |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: evidenceWriter = EvidenceWriter |
| 100 | conditional-expression | 조건에 따라 결과식을 선택합니다: automatic ? "AUTO TPM" : "MANUAL" |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.PowerMeasure.Start(targets, _session, this, guard.Token, automatic ? "AUTO TPM" : "MANUAL", trace: evidenceWriter.Enqueue, runId: _runId) |
| 100 | local-declaration | 지역 변수를 선언합니다: var operation = manager.PowerMeasure.Start(targets, _session, this, guard.Token, automatic ? "AUTO TPM" : "MANUAL", trace: evidenceWriter.Enqueue, runId: _runId); |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: operation = manager.PowerMeasure.Start(targets, _session, this, guard.Token, automatic ? "AUTO TPM" : "MANUAL", trace: evidenceWriter.Enqueue, runId: _runId) |
| 102 | assignment | 값을 대상에 대입합니다: started = true |
| 103 | await | 비동기 완료를 기다립니다: await operation.ConfigureAwait(false) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: operation.ConfigureAwait(false) |
| 105 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (stageError is not null && !token.IsCancellationRequested) |
| 107 | throw | 예외를 발생/전달합니다: throw stageError; |
| 109 | finally | 종료 정리 구간입니다: finally |
| 111 | await | 비동기 완료를 기다립니다: await Task.WhenAll(watching, refreshing).ConfigureAwait(false) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: guard.Cancel() |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(watching, refreshing).ConfigureAwait(false) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(watching, refreshing) |
| 112 | if | 조건에 따라 분기합니다: if (started) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.PowerMeasure.GetSnapshot() |
| 114 | local-declaration | 지역 변수를 선언합니다: var snapshot = manager.PowerMeasure.GetSnapshot(); |
| 114 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = manager.PowerMeasure.GetSnapshot() |
| 116 | assignment | 값을 대상에 대입합니다: _result = snapshot |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReportCsv() |
| 116 | if | 조건에 따라 분기합니다: if (snapshot.RunId == _runId) |
| 119 | if | 조건에 따라 분기합니다: if (stageError is not null) |
| 119 | throw | 예외를 발생/전달합니다: throw stageError; |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 실행의 파워 측정 결과를 찾을 수 없습니다.") |
| 121 | if | 조건에 따라 분기합니다: if (_result is null) |
| 121 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 실행의 파워 측정 결과를 찾을 수 없습니다."); |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _result.Heads.Where(h => h.State != "OK").ToArray() |
| 122 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _result.Heads.Where(h => h.State != "OK") |
| 122 | local-declaration | 지역 변수를 선언합니다: var failed = _result.Heads.Where(h => h.State != "OK").ToArray(); |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: failed = _result.Heads.Where(h => h.State != "OK").ToArray() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(string.Join("\n", failed.Select(h => $"HEAD {h.Target.HeadNo:00}: {h.State} / {h.Message}"))) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join("\n", failed.Select(h => $"HEAD {h.Target.HeadNo:00}: {h.State} / {h.Message}")) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: failed.Select(h => $"HEAD {h.Target.HeadNo:00}: {h.State} / {h.Message}") |
| 123 | if | 조건에 따라 분기합니다: if (failed.Length > 0) |
| 123 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(string.Join("\n", failed.Select(h => $"HEAD {h.Target.HeadNo:00}: {h.State} / {h.Message}"))); |
| 124 | assignment | 값을 대상에 대입합니다: _measured = true |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("MEASURED", $"{_result.Heads.Count} Heads OK") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log(error is OperationCanceledException ? "STOPPED" : "FAILED", error.Message) |
| 127 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 127 | conditional-expression | 조건에 따라 결과식을 선택합니다: error is OperationCanceledException ? "STOPPED" : "FAILED" |
| 127 | throw | 예외를 발생/전달합니다: throw; |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.Release() |
| 128 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Measure"]
 N0["L76 try"]
 M -->|포함| N0
 N1["L78 if"]
 N0 -->|포함| N1
 N2["L84 try"]
 N0 -->|포함| N2
 N3["L84 while"]
 N2 -->|포함| N3
 N4["L85 catch"]
 N2 -->|포함| N4
 N5["L86 catch"]
 N2 -->|포함| N5
 N6["L92 try"]
 N0 -->|포함| N6
 N7["L93 catch"]
 N6 -->|포함| N7
 N8["L94 catch"]
 N6 -->|포함| N8
 N9["L97 try"]
 N0 -->|포함| N9
 N10["L105 catch"]
 N9 -->|포함| N10
 N11["L109 finally"]
 N9 -->|포함| N11
 N12["L112 if"]
 N11 -->|포함| N12
 N13["L116 if"]
 N12 -->|포함| N13
 N14["L119 if"]
 N0 -->|포함| N14
 N15["L121 if"]
 N0 -->|포함| N15
 N16["L123 if"]
 N0 -->|포함| N16
 N17["L127 catch"]
 N0 -->|포함| N17
 N18["L128 finally"]
 N0 -->|포함| N18
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Save` · L130–148

[Drilling.Common/Interface/CPowerMeasureRun.cs:130–148](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L130-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Save(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L152-L152) | Save | False |
| [Drilling.UI/CRootView.cs:3300–3300](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L3300-L3300) | (run ?? throw new InvalidOperationException("TPM 측정이 필요합니다.")).Save | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 132 | _gate.WaitAsync(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 132 | _gate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 136 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 137 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 140 | manager.Recipe().SavePowerMeasureAngles(recipe.Id, _result.Heads.ToDictionary(h => h.Target.HeadNo, h => h.Angle!.Value), token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 140 | manager.Recipe().SavePowerMeasureAngles | resolved | System.Threading.Tasks.Task Drilling.Common.Managers.CRecipeManager.SavePowerMeasureAngles(string, System.Collections.Generic.IReadOnlyDictionary<int, double>, System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:113 |
| 140 | manager.Recipe | resolved | Drilling.Common.Managers.CRecipeManager Drilling.Common.Managers.CManager.Recipe() · Drilling.Common/Managers/CManager.cs:331 |
| 140 | _result.Heads.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, double> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>.ToDictionary<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, int, double>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, int>, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD, double>) |
| 142 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 144 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 145 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 147 | _gate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 132 | await | 비동기 완료를 기다립니다: await _gate.WaitAsync(token).ConfigureAwait(false) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync(token).ConfigureAwait(false) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync(token) |
| 133 | try | 예외 처리 범위입니다: try |
| 135 | if | 조건에 따라 분기합니다: if (_saved) |
| 135 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 136 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("정상 완료된 파워 측정 결과가 없습니다.") |
| 136 | if | 조건에 따라 분기합니다: if (!_measured &#124;&#124; _result is null) |
| 136 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("정상 완료된 파워 측정 결과가 없습니다."); |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("RECIPE_SAVE_REQUEST", $"Recipe ATT 각도 저장 요청: {recipe.Id}") |
| 138 | try | 예외 처리 범위입니다: try |
| 140 | await | 비동기 완료를 기다립니다: await manager.Recipe().SavePowerMeasureAngles(recipe.Id, _result.Heads.ToDictionary(h => h.Target.HeadNo, h => h.Angle!.Value), token).ConfigureAwait(false) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Recipe().SavePowerMeasureAngles(recipe.Id, _result.Heads.ToDictionary(h => h.Target.HeadNo, h => h.Angle!.Value), token).ConfigureAwait(false) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Recipe().SavePowerMeasureAngles(recipe.Id, _result.Heads.ToDictionary(h => h.Target.HeadNo, h => h.Angle!.Value), token) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Recipe() |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _result.Heads.ToDictionary(h => h.Target.HeadNo, h => h.Angle!.Value) |
| 141 | assignment | 값을 대상에 대입합니다: _saved = true |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("SAVED", $"Recipe ATT 각도 저장 완료: {recipe.Id}") |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("RECIPE_SAVE_STOPPED", "Recipe 각도 저장 취소; Table 저장 상태와 별도") |
| 144 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 144 | throw | 예외를 발생/전달합니다: throw; |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("RECIPE_SAVE_FAILED", error.Message) |
| 145 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 145 | throw | 예외를 발생/전달합니다: throw; |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.Release() |
| 147 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Save"]
 N0["L133 try"]
 M -->|포함| N0
 N1["L135 if"]
 N0 -->|포함| N1
 N2["L136 if"]
 N0 -->|포함| N2
 N3["L138 try"]
 N0 -->|포함| N3
 N4["L144 catch"]
 N3 -->|포함| N4
 N5["L145 catch"]
 N3 -->|포함| N5
 N6["L147 finally"]
 N0 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Execute` · L149–160

[Drilling.Common/Interface/CPowerMeasureRun.cs:149–160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L149-L160)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Execute(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:6399–6399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L6399-L6399) | CPowerTableFile.CreateRun(_manager, recipe, targets, automatic: false, onLogWarning: CRecipeConfirmDialog.PostPowerLogWarning).Execute | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 152 | Prepare(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 152 | Prepare | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Prepare(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:58 |
| 152 | Measure(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 152 | Measure | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Measure(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:73 |
| 152 | Save(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 152 | Save | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureRun.Save(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:130 |
| 156 | DisposeAsync().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredValueTaskAwaitable System.Threading.Tasks.ValueTask.ConfigureAwait(bool) |
| 156 | DisposeAsync | resolved | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureRun.DisposeAsync() · Drilling.Common/Interface/CPowerMeasureRun.cs:161 |
| 158 | new AggregateException | resolved | System.AggregateException.AggregateException(string?, params System.Exception[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 151 | local-declaration | 지역 변수를 선언합니다: Exception? operationError = null; |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: operationError = null |
| 152 | await | 비동기 완료를 기다립니다: await Prepare(token).ConfigureAwait(false) |
| 152 | await | 비동기 완료를 기다립니다: await Measure(token).ConfigureAwait(false) |
| 152 | await | 비동기 완료를 기다립니다: await Save(token).ConfigureAwait(false) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepare(token).ConfigureAwait(false) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Prepare(token) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measure(token).ConfigureAwait(false) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measure(token) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(token).ConfigureAwait(false) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Save(token) |
| 152 | try | 예외 처리 범위입니다: try |
| 153 | assignment | 값을 대상에 대입합니다: operationError = error |
| 153 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 153 | throw | 예외를 발생/전달합니다: throw; |
| 154 | finally | 종료 정리 구간입니다: finally |
| 156 | await | 비동기 완료를 기다립니다: await DisposeAsync().ConfigureAwait(false) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisposeAsync().ConfigureAwait(false) |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: DisposeAsync() |
| 156 | try | 예외 처리 범위입니다: try |
| 157 | catch | 지정 예외를 처리합니다: catch (Exception error) when (operationError is not null) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException("파워 보정 작업과 종료 처리 오류", operationError, error) |
| 158 | throw | 예외를 발생/전달합니다: throw new AggregateException("파워 보정 작업과 종료 처리 오류", operationError, error); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Execute"]
 N0["L152 try"]
 M -->|포함| N0
 N1["L153 catch"]
 N0 -->|포함| N1
 N2["L154 finally"]
 N0 -->|포함| N2
 N3["L156 try"]
 N2 -->|포함| N3
 N4["L157 catch"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisposeAsync` · L161–203

[Drilling.Common/Interface/CPowerMeasureRun.cs:161–203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L161-L203)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureRun.DisposeAsync() |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.ValueTask |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L156-L156) | DisposeAsync | False |
| [Drilling.UI/CRootView.cs:3294–3294](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L3294-L3294) | run.DisposeAsync | False |
| [Drilling.UI/CRootView.cs:3301–3301](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L3301-L3301) | run.DisposeAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 163 | _gate.WaitAsync().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 163 | _gate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync() |
| 169 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 172 | _session.DisposeAsync().ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredValueTaskAwaitable System.Threading.Tasks.ValueTask.ConfigureAwait(bool) |
| 172 | _session.DisposeAsync | resolved | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureDeviceSession.DisposeAsync() · Drilling.Common/Interface/CPowerMeasureRun.cs:514 |
| 174 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 176 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 185 | saveUnifiedReport | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_REPORT>.Invoke(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| 185 | CreateReport | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT Drilling.Common.Interface.CPowerMeasureRun.CreateReport() · Drilling.Common/Interface/CPowerMeasureRun.cs:223 |
| 186 | _logErrors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 192 | _evidenceWriter.CompleteAsync(TimeSpan.FromSeconds(2)).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<bool> System.Threading.Tasks.Task<bool>.ConfigureAwait(bool) |
| 192 | _evidenceWriter.CompleteAsync | resolved | System.Threading.Tasks.Task<bool> Drilling.Common.Interface.CPowerMeasureEvidenceWriter.CompleteAsync(System.TimeSpan) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:145 |
| 192 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 194 | _logErrors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 196 | _logErrors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 198 | CPowerLogWarning.Notify | resolved | void Drilling.Common.Interface.CPowerLogWarning.Notify(System.Action<string>?, string) · Drilling.Common/Interface/CPowerMeasureReport.cs:20 |
| 198 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 200 | System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(releaseError).Throw | resolved | void System.Runtime.ExceptionServices.ExceptionDispatchInfo.Throw() |
| 200 | System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture | resolved | System.Runtime.ExceptionServices.ExceptionDispatchInfo System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(System.Exception) |
| 202 | _gate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 163 | await | 비동기 완료를 기다립니다: await _gate.WaitAsync().ConfigureAwait(false) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync().ConfigureAwait(false) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.WaitAsync() |
| 164 | try | 예외 처리 범위입니다: try |
| 166 | local-declaration | 지역 변수를 선언합니다: Exception? releaseError = null; |
| 166 | variable-initializer | 변수의 초기값을 지정합니다: releaseError = null |
| 167 | if | 조건에 따라 분기합니다: if (!_released) |
| 169 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("RELEASE_REQUEST", "출사 OFF와 Stage lease 해제 요청") |
| 170 | try | 예외 처리 범위입니다: try |
| 172 | await | 비동기 완료를 기다립니다: await _session.DisposeAsync().ConfigureAwait(false) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.DisposeAsync().ConfigureAwait(false) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.DisposeAsync() |
| 173 | assignment | 값을 대상에 대입합니다: _released = true |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("RELEASED", "출사 OFF 및 Stage lease 해제 완료") |
| 176 | assignment | 값을 대상에 대입합니다: releaseError = error |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("RELEASE_FAILED", error.Message) |
| 176 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 180 | if | 조건에 따라 분기합니다: if (!_summaryAttempted) |
| 182 | assignment | 값을 대상에 대입합니다: _summaryAttempted = true |
| 183 | if | 조건에 따라 분기합니다: if (saveUnifiedReport is not null) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saveUnifiedReport(CreateReport()) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateReport() |
| 185 | try | 예외 처리 범위입니다: try |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _logErrors.Add("통합 로그 · " + error.Message) |
| 186 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 188 | if | 조건에 따라 분기합니다: if (_evidenceWriter is not null) |
| 190 | try | 예외 처리 범위입니다: try |
| 192 | await | 비동기 완료를 기다립니다: await _evidenceWriter.CompleteAsync(TimeSpan.FromSeconds(2)).ConfigureAwait(false) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _evidenceWriter.CompleteAsync(TimeSpan.FromSeconds(2)).ConfigureAwait(false) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _evidenceWriter.CompleteAsync(TimeSpan.FromSeconds(2)) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 193 | if | 조건에 따라 분기합니다: if (LiveEvidenceDrainTimedOut &#124;&#124; LiveEvidenceDropped > 0 &#124;&#124; LiveEvidenceSinkFailures > 0) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _logErrors.Add("상태 로그 · 일부 기록을 확인하지 못했습니다.") |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _logErrors.Add("상태 로그 · " + error.Message) |
| 196 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerLogWarning.Notify(onLogWarning, string.Join(Environment.NewLine, _logErrors)) |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(Environment.NewLine, _logErrors) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(releaseError).Throw() |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Runtime.ExceptionServices.ExceptionDispatchInfo.Capture(releaseError) |
| 200 | if | 조건에 따라 분기합니다: if (releaseError is not null) |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _gate.Release() |
| 202 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["DisposeAsync"]
 N0["L164 try"]
 M -->|포함| N0
 N1["L167 if"]
 N0 -->|포함| N1
 N2["L170 try"]
 N1 -->|포함| N2
 N3["L176 catch"]
 N2 -->|포함| N3
 N4["L180 if"]
 N0 -->|포함| N4
 N5["L183 if"]
 N4 -->|포함| N5
 N6["L185 try"]
 N5 -->|포함| N6
 N7["L186 catch"]
 N6 -->|포함| N7
 N8["L188 if"]
 N4 -->|포함| N8
 N9["L190 try"]
 N8 -->|포함| N9
 N10["L193 if"]
 N9 -->|포함| N10
 N11["L196 catch"]
 N9 -->|포함| N11
 N12["L200 if"]
 N0 -->|포함| N12
 N13["L202 finally"]
 N0 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReportCsv` · L205–221

[Drilling.Common/Interface/CPowerMeasureRun.cs:205–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L205-L221)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureRun.ReportCsv() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L116-L116) | ReportCsv | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 213 | saveReport | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.Common.Interface.ST_POWER_MEASURE_REPORT>.Invoke(Drilling.Common.Interface.ST_POWER_MEASURE_REPORT) |
| 213 | CreateReport | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT Drilling.Common.Interface.CPowerMeasureRun.CreateReport() · Drilling.Common/Interface/CPowerMeasureRun.cs:223 |
| 214 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |
| 218 | _logErrors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |
| 219 | Log | resolved | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) · Drilling.Common/Interface/CPowerMeasureRun.cs:235 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 207 | if | 조건에 따라 분기합니다: if (_reported &#124;&#124; _result is null) |
| 207 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 208 | assignment | 값을 대상에 대입합니다: _reported = true |
| 209 | assignment | 값을 대상에 대입합니다: _measurementFinished = DateTimeOffset.Now |
| 210 | try | 예외 처리 범위입니다: try |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: saveReport(CreateReport()) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateReport() |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("REPORT_SAVED", "측정 CSV 저장 완료") |
| 216 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _logErrors.Add("측정 CSV · " + error.Message) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Log("REPORT_SAVE_FAILED", error.Message) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReportCsv"]
 N0["L207 if"]
 M -->|포함| N0
 N1["L210 try"]
 M -->|포함| N1
 N2["L216 catch"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateReport` · L223–233

[Drilling.Common/Interface/CPowerMeasureRun.cs:223–233](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L223-L233)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT Drilling.Common.Interface.CPowerMeasureRun.CreateReport() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:185–185](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L185-L185) | CreateReport | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L213-L213) | CreateReport | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 225 | new ST_POWER_MEASURE_SNAPSHOT | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.ST_POWER_MEASURE_SNAPSHOT(bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>, string) · Drilling.Common/Interface/CPowerMeasureService.cs:373 |
| 226 | new Dictionary<int, bool> | resolved | System.Collections.Generic.Dictionary<int, bool>.Dictionary() |
| 227 | targets.ToDictionary | resolved | System.Collections.Generic.Dictionary<int, bool> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.ToDictionary<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int, bool>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>, System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, bool>) |
| 227 | _session.IsSimulation | resolved | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.IsSimulation(int) · Drilling.Common/Interface/CPowerMeasureRun.cs:269 |
| 228 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT.ST_POWER_MEASURE_REPORT(string, string, System.DateTimeOffset, System.DateTimeOffset, Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT, System.Collections.Generic.IReadOnlyDictionary<int, bool>) · Drilling.Common/Interface/CPowerMeasureReport.cs:7 |
| 231 | _lifecycle.ToArray | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE[] System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE>.ToArray() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 225 | assignment | 값을 대상에 대입합니다: RunId = _runId |
| 225 | assignment | 값을 대상에 대입합니다: Origin = ExecutionMode |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_POWER_MEASURE_SNAPSHOT(false, [], "NOT_STARTED") { RunId = _runId, Origin = ExecutionMode } |
| 225 | local-declaration | 지역 변수를 선언합니다: var snapshot = _result ?? new ST_POWER_MEASURE_SNAPSHOT(false, [], "NOT_STARTED") { RunId = _runId, Origin = ExecutionMode }; |
| 225 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = _result ?? new ST_POWER_MEASURE_SNAPSHOT(false, [], "NOT_STARTED") { RunId = _runId, Origin = ExecutionMode } |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, bool>() |
| 226 | conditional-expression | 조건에 따라 결과식을 선택합니다: _result is null ? new Dictionary<int, bool>() : targets.ToDictionary(t => t.HeadNo, t => _session.IsSimulation(t.HeadNo)) |
| 226 | local-declaration | 지역 변수를 선언합니다: var simulation = _result is null ? new Dictionary<int, bool>() : targets.ToDictionary(t => t.HeadNo, t => _session.IsSimulation(t.HeadNo)); |
| 226 | variable-initializer | 변수의 초기값을 지정합니다: simulation = _result is null ? new Dictionary<int, bool>() : targets.ToDictionary(t => t.HeadNo, t => _session.IsSimulation(t.HeadNo)) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.ToDictionary(t => t.HeadNo, t => _session.IsSimulation(t.HeadNo)) |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.IsSimulation(t.HeadNo) |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(recipe.Id, ExecutionMode, _started, _measurementFinished ?? DateTimeOffset.Now, snapshot, simulation) { ExecutionMode = ExecutionMode, Trigger = Trigger, IncludeHeadResults = _result is not null, Lifecycle = _lifecyc… |
| 228 | return | 호출자에게 값 또는 제어를 반환합니다: return new(recipe.Id, ExecutionMode, _started, _measurementFinished ?? DateTimeOffset.Now, snapshot, simulation) { ExecutionMode = ExecutionMode, Trigger = Trigger, IncludeHeadResults = _result is not null, Lifecycle = _lifecycle. |
| 230 | assignment | 값을 대상에 대입합니다: ExecutionMode = ExecutionMode |
| 230 | assignment | 값을 대상에 대입합니다: Trigger = Trigger |
| 231 | assignment | 값을 대상에 대입합니다: IncludeHeadResults = _result is not null |
| 231 | assignment | 값을 대상에 대입합니다: Lifecycle = _lifecycle.ToArray() |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lifecycle.ToArray() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Log` · L235–240

[Drilling.Common/Interface/CPowerMeasureRun.cs:235–240](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L235-L240)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureRun.Log(string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | string | None | False /  |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L64-L64) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L68-L68) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L70-L70) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L125-L125) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L127-L127) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L137-L137) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L142-L142) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L144-L144) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L145-L145) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:169–169](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L169-L169) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L174-L174) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:176–176](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L176-L176) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:214–214](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L214-L214) | Log | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:219–219](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L219-L219) | Log | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 237 | _lifecycle.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE>.Add(Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE) |
| 237 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_LIFECYCLE.ST_POWER_MEASURE_LIFECYCLE(long, System.DateTimeOffset, string, string) · Drilling.Common/Interface/CPowerMeasureReport.cs:4 |
| 238 | EvidenceWriter.EnqueueState | resolved | void Drilling.Common.Interface.CPowerMeasureEvidenceWriter.EnqueueState(string, string) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:139 |
| 239 | _logErrors.Add | resolved | void System.Collections.Generic.List<string>.Add(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _lifecycle.Add(new(_lifecycle.Count + 1L, DateTimeOffset.UtcNow, state, message)) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_lifecycle.Count + 1L, DateTimeOffset.UtcNow, state, message) |
| 238 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EvidenceWriter.EnqueueState(state, $"RunId={_runId}; Recipe={recipe.Id}; Origin={ExecutionMode}; Trigger={Trigger}; {message}") |
| 238 | try | 예외 처리 범위입니다: try |
| 239 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _logErrors.Add("상태 로그 · " + error.Message) |
| 239 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 239 | if | 조건에 따라 분기합니다: if (_logErrors.Count == 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Log"]
 N0["L238 try"]
 M -->|포함| N0
 N1["L239 catch"]
 N0 -->|포함| N1
 N2["L239 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WriteState` · L242–242

[Drilling.Common/Interface/CPowerMeasureRun.cs:242–242](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L242-L242)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureRun.WriteState(string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | string | None | False /  |
| message | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 242 | manager.Log().WriteStationState | resolved | void Drilling.Common.Log.CLogManager.WriteStationState(string, string, string, string) · Drilling.Common/Log/CLogManager.cs:175 |
| 242 | manager.Log | resolved | Drilling.Common.Log.CLogManager Drilling.Common.Managers.CManager.Log() · Drilling.Common/Managers/CManager.cs:384 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Log().WriteStationState("POWERMEASURE", state, "TPM", message) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Log() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LogEvidence` · L243–248

[Drilling.Common/Interface/CPowerMeasureRun.cs:243–248](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L243-L248)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureRun.LogEvidence(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| entry | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 247 | manager.Log().WriteStationState | resolved | void Drilling.Common.Log.CLogManager.WriteStationState(string, string, string, string) · Drilling.Common/Log/CLogManager.cs:175 |
| 247 | manager.Log | resolved | Drilling.Common.Log.CLogManager Drilling.Common.Managers.CManager.Log() · Drilling.Common/Managers/CManager.cs:384 |
| 247 | CPowerMeasureEvidence.Format | resolved | string Drilling.Common.Interface.CPowerMeasureEvidence.Format(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE, string, bool) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:86 |
| 247 | _session.IsSimulation | resolved | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.IsSimulation(int) · Drilling.Common/Interface/CPowerMeasureRun.cs:269 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Log().WriteStationState("POWERMEASURE", "EVIDENCE", "TPM", CPowerMeasureEvidence.Format(entry, recipe.Id, _session.IsSimulation(entry.HeadNo))) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Log() |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureEvidence.Format(entry, recipe.Id, _session.IsSimulation(entry.HeadNo)) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.IsSimulation(entry.HeadNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FindStart` · L249–249

[Drilling.Common/Interface/CPowerMeasureRun.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L249-L249)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.Common.Interface.CPowerMeasureRun.FindStart(int, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_START |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| power | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 249 | tables(headNo, _session.IsSimulation(headNo)).FindStart | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.ST_POWER_MEASURE_START Drilling.Common.Interface.IPowerMeasureTable.FindStart(int, double, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:432 |
| 249 | tables | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.IPowerMeasureTable System.Func<int, bool, Drilling.Common.Interface.IPowerMeasureTable>.Invoke(int, bool) |
| 249 | _session.IsSimulation | resolved | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.IsSimulation(int) · Drilling.Common/Interface/CPowerMeasureRun.cs:269 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tables(headNo, _session.IsSimulation(headNo)).FindStart(headNo, power, token) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tables(headNo, _session.IsSimulation(headNo)) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.IsSimulation(headNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveMeasurement` · L250–250

[Drilling.Common/Interface/CPowerMeasureRun.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L250-L250)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureRun.SaveMeasurement(int, double, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:285:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| headNo | int | None | False /  |
| angle | double | None | False /  |
| measuredPower | double | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 250 | tables(headNo, _session.IsSimulation(headNo)).SaveMeasurement | resolved · 동적 구현 선택 가능 | void Drilling.Common.Interface.IPowerMeasureTable.SaveMeasurement(int, double, double, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureService.cs:433 |
| 250 | tables | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.IPowerMeasureTable System.Func<int, bool, Drilling.Common.Interface.IPowerMeasureTable>.Invoke(int, bool) |
| 250 | _session.IsSimulation | resolved | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.IsSimulation(int) · Drilling.Common/Interface/CPowerMeasureRun.cs:269 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tables(headNo, _session.IsSimulation(headNo)).SaveMeasurement(headNo, angle, measuredPower, token) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: tables(headNo, _session.IsSimulation(headNo)) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _session.IsSimulation(headNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_routes` · L256–256

[Drilling.Common/Interface/CPowerMeasureRun.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L256-L256)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPowerMeasureDeviceSession.Route> Drilling.Common.Interface.CPowerMeasureDeviceSession._routes |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPowerMeasureDeviceSession.Route> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 256 | variable-initializer | 변수의 초기값을 지정합니다: _routes = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_attenuators` · L257–257

[Drilling.Common/Interface/CPowerMeasureRun.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L257-L257)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAttenuatorPositioningService> Drilling.Common.Interface.CPowerMeasureDeviceSession._attenuators |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAttenuatorPositioningService> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 257 | variable-initializer | 변수의 초기값을 지정합니다: _attenuators = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_emissionGate` · L258–258

[Drilling.Common/Interface/CPowerMeasureRun.cs:258–258](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L258-L258)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.SemaphoreSlim Drilling.Common.Interface.CPowerMeasureDeviceSession._emissionGate |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.SemaphoreSlim |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 258 | new | resolved | System.Threading.SemaphoreSlim.SemaphoreSlim(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(1, 1) |
| 258 | variable-initializer | 변수의 초기값을 지정합니다: _emissionGate = new(1, 1) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_emitting` · L259–259

[Drilling.Common/Interface/CPowerMeasureRun.cs:259–259](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L259-L259)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Concurrent.ConcurrentDictionary<int, byte> Drilling.Common.Interface.CPowerMeasureDeviceSession._emitting |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Concurrent.ConcurrentDictionary<int, byte> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 259 | new | resolved | System.Collections.Concurrent.ConcurrentDictionary<int, byte>.ConcurrentDictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 259 | variable-initializer | 변수의 초기값을 지정합니다: _emitting = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_flagMayBeOn` · L260–260

[Drilling.Common/Interface/CPowerMeasureRun.cs:260–260](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L260-L260)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureDeviceSession._flagMayBeOn |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stage` · L261–261

[Drilling.Common/Interface/CPowerMeasureRun.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L261-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Station.CStageReviewSequences.Session? Drilling.Common.Interface.CPowerMeasureDeviceSession._stage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Station.CStageReviewSequences.Session? |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageDevice` · L262–262

[Drilling.Common/Interface/CPowerMeasureRun.cs:262–262](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L262-L262)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureDeviceSession._stageDevice |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StageTolerance` · L263–263

[Drilling.Common/Interface/CPowerMeasureRun.cs:263–263](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L263-L263)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double Drilling.Common.Interface.CPowerMeasureDeviceSession.StageTolerance |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 263 | CPowerMeasureRun.Number | resolved | double Drilling.Common.Interface.CPowerMeasureRun.Number(Drilling.Common.Managers.CSettingManager, string, double) · Drilling.Common/Interface/CPowerMeasureRun.cs:47 |
| 263 | manager.Setting | resolved | Drilling.Common.Managers.CSettingManager Drilling.Common.Managers.CManager.Setting() · Drilling.Common/Managers/CManager.cs:336 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureRun.Number(manager.Setting(), "TPM_STAGE_Y_TOLERANCE_MM", .03) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Setting() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `TimeoutMs` · L264–264

[Drilling.Common/Interface/CPowerMeasureRun.cs:264–264](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L264-L264)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.Common.Interface.CPowerMeasureDeviceSession.TimeoutMs |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 264 | Math.Clamp | resolved | int System.Math.Clamp(int, int, int) |
| 264 | CPowerMeasureRun.Integer | resolved | int Drilling.Common.Interface.CPowerMeasureRun.Integer(Drilling.Common.Managers.CSettingManager, string, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:53 |
| 264 | manager.Setting | resolved | Drilling.Common.Managers.CSettingManager Drilling.Common.Managers.CManager.Setting() · Drilling.Common/Managers/CManager.cs:336 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Clamp(CPowerMeasureRun.Integer(manager.Setting(), "TPM_OPERATION_TIMEOUT_MS", 30000), 100, 120000) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureRun.Integer(manager.Setting(), "TPM_OPERATION_TIMEOUT_MS", 30000) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Setting() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Interfaces` · L265–265

[Drilling.Common/Interface/CPowerMeasureRun.cs:265–265](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L265-L265)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Interface.CPowerMeasureDeviceSession.Interfaces |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.CInterfaceManager |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 265 | manager.Interface | resolved | Drilling.Common.Interface.CInterfaceManager Drilling.Common.Managers.CManager.Interface() · Drilling.Common/Managers/CManager.cs:351 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Interface() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Automation` · L266–266

[Drilling.Common/Interface/CPowerMeasureRun.cs:266–266](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L266-L266)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Automation.CAutomationManager Drilling.Common.Interface.CPowerMeasureDeviceSession.Automation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Automation.CAutomationManager |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 266 | manager.Automation | resolved | Drilling.Common.Automation.CAutomationManager Drilling.Common.Managers.CManager.Automation() · Drilling.Common/Managers/CManager.cs:356 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Automation() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `StageFeedbackIds` · L267–267

[Drilling.Common/Interface/CPowerMeasureRun.cs:267–267](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L267-L267)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.Common.Interface.CPowerMeasureDeviceSession.StageFeedbackIds |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 267 | variable-initializer | 변수의 초기값을 지정합니다: StageFeedbackIds = ["MOTOR_STAGE_Y_CUR_POS", "MOTOR_STAGE_Y_BUSY"] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Sim` · L268–268

[Drilling.Common/Interface/CPowerMeasureRun.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L268-L268)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.Sim(Drilling.Common.Interface.EN_EQP_MODULE, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| module | Drilling.Common.Interface.EN_EQP_MODULE | None | False /  |
| no | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L269-L269) | Sim | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L269-L269) | Sim | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:496–496](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L496-L496) | Sim | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 268 | Interfaces.GetInterfaceCommunicationList(module).Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>.Any<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>(System.Func<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS, bool>) |
| 268 | Interfaces.GetInterfaceCommunicationList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS> Drilling.Common.Interface.CInterfaceManager.GetInterfaceCommunicationList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:526 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.GetInterfaceCommunicationList(module).Any(d => d.Number == no && d.IsSimulation) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.GetInterfaceCommunicationList(module) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IsSimulation` · L269–269

[Drilling.Common/Interface/CPowerMeasureRun.cs:269–269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L269-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.IsSimulation(int) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L227-L227) | _session.IsSimulation | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:247–247](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L247-L247) | _session.IsSimulation | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:249–249](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L249-L249) | _session.IsSimulation | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:250–250](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L250-L250) | _session.IsSimulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 269 | Sim | resolved | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.Sim(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:268 |
| 269 | Sim | resolved | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.Sim(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:268 |
| 269 | Automation.IsSimul | resolved | bool Drilling.Common.Automation.CAutomationManager.IsSimul(int) · Drilling.Common/Automation/CAutomationManager.cs:63 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sim(EN_EQP_MODULE.PowerMeter, head - 1) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sim(EN_EQP_MODULE.Attenuator, head - 1) |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.IsSimul(_routes[head].X.AutomationNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Connected` · L270–274

[Drilling.Common/Interface/CPowerMeasureRun.cs:270–274](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L270-L274)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| module | Drilling.Common.Interface.EN_EQP_MODULE | None | False /  |
| no | int | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:285–285](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L285-L285) | Connected | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L362-L362) | Connected | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:362–362](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L362-L362) | Connected | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:415–415](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L415-L415) | Connected | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:437–437](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L437-L437) | Connected | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L455-L455) | Connected | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:493–493](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L493-L493) | Connected | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 272 | Interfaces.GetInterfaceCommunicationList(module).FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS>(System.Func<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS, bool>) |
| 272 | Interfaces.GetInterfaceCommunicationList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_COMM_STATUS> Drilling.Common.Interface.CInterfaceManager.GetInterfaceCommunicationList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:526 |
| 273 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.GetInterfaceCommunicationList(module).FirstOrDefault(d => d.Number == no) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.GetInterfaceCommunicationList(module) |
| 272 | local-declaration | 지역 변수를 선언합니다: var device = Interfaces.GetInterfaceCommunicationList(module).FirstOrDefault(d => d.Number == no); |
| 272 | variable-initializer | 변수의 초기값을 지정합니다: device = Interfaces.GetInterfaceCommunicationList(module).FirstOrDefault(d => d.Number == no) |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"{module} {no}: 연결되어 있지 않습니다.") |
| 273 | if | 조건에 따라 분기합니다: if (device is null &#124;&#124; (!device.IsSimulation && device.ConnectionState != EN_COMM_STATE.Online)) |
| 273 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"{module} {no}: 연결되어 있지 않습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Connected"]
 N0["L273 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StageSnapshot` · L275–290

[Drilling.Common/Interface/CPowerMeasureRun.cs:275–290](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L275-L290)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | (System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Values, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Map) Drilling.Common.Interface.CPowerMeasureDeviceSession.StageSnapshot() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | (System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Values, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Map) |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:310–310](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L310-L310) | StageSnapshot | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:323–323](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L323-L323) | StageSnapshot | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 277 | manager.Alarm().CurAlarm.Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Alarm.ST_ALARM_DATA>.Any<Drilling.Common.Alarm.ST_ALARM_DATA>(System.Func<Drilling.Common.Alarm.ST_ALARM_DATA, bool>) |
| 277 | manager.Alarm | resolved | Drilling.Common.Alarm.CAlarmManager Drilling.Common.Managers.CManager.Alarm() · Drilling.Common/Managers/CManager.cs:374 |
| 278 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 279 | Interfaces.Melsec.GetCachedSnapshot | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Drilling.Common.Interface.CMelsec.GetCachedSnapshot(System.Collections.Generic.IEnumerable<string>, out System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>) · Drilling.Common/Interface/Melsec/CMelsec.cs:2594 |
| 282 | map.FirstOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 283 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 283 | r.Address.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 284 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 285 | Connected | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:270 |
| 286 | id.EndsWith | resolved | bool string.EndsWith(string) |
| 287 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Alarm().CurAlarm.Any(a => a.Severity == Drilling.Common.Alarm.EN_ALARM_LEVEL.Critical) |
| 277 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Alarm() |
| 277 | if | 조건에 따라 분기합니다: if (manager.Alarm().CurAlarm.Any(a => a.Severity == Drilling.Common.Alarm.EN_ALARM_LEVEL.Critical)) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("HEAVY 알람을 RESET한 후 파워 측정을 시작해 주세요.") |
| 278 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("HEAVY 알람을 RESET한 후 파워 측정을 시작해 주세요."); |
| 279 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.Melsec.GetCachedSnapshot(StageFeedbackIds, out var map) |
| 279 | local-declaration | 지역 변수를 선언합니다: var values = Interfaces.Melsec.GetCachedSnapshot(StageFeedbackIds, out var map); |
| 279 | variable-initializer | 변수의 초기값을 지정합니다: values = Interfaces.Melsec.GetCachedSnapshot(StageFeedbackIds, out var map) |
| 280 | foreach | 컬렉션 요소를 순회합니다: foreach (var id in StageFeedbackIds) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.FirstOrDefault(r => r.Use && r.Id == id && r.Direction == EN_MELSEC_DIRECTION.In && r.Access != EN_MELSEC_ACCESS.Write && !string.IsNullOrWhiteSpace(r.Address) && !r.Address.Equals("UNASSIGNED", StringComparison.Ordi… |
| 282 | local-declaration | 지역 변수를 선언합니다: var row = map.FirstOrDefault(r => r.Use && r.Id == id && r.Direction == EN_MELSEC_DIRECTION.In && r.Access != EN_MELSEC_ACCESS.Write && !string.IsNullOrWhiteSpace(r.Address) && !r.Address.Equals("UNASSIGNED", StringComparison.Ordi |
| 282 | variable-initializer | 변수의 초기값을 지정합니다: row = map.FirstOrDefault(r => r.Use && r.Id == id && r.Direction == EN_MELSEC_DIRECTION.In && r.Access != EN_MELSEC_ACCESS.Write && !string.IsNullOrWhiteSpace(r.Address) && !r.Address.Equals("UNASSIGNED", StringComparison.OrdinalI |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(r.Address) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: r.Address.Equals("UNASSIGNED", StringComparison.OrdinalIgnoreCase) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Stage Y 입력 맵이 없습니다: {id}") |
| 284 | if | 조건에 따라 분기합니다: if (row is null) |
| 284 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Stage Y 입력 맵이 없습니다: {id}"); |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connected(EN_EQP_MODULE.Melsec, row.DeviceNo) |
| 286 | assignment | 값을 대상에 대입합니다: _stageDevice = row.DeviceNo |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.EndsWith("CUR_POS") |
| 286 | if | 조건에 따라 분기합니다: if (id.EndsWith("CUR_POS")) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Stage Y 위치와 BUSY는 같은 MELSEC 장치의 입력이어야 합니다.") |
| 287 | else | 앞 조건이 거짓인 경로입니다: else |
| 287 | if | 조건에 따라 분기합니다: if (row.DeviceNo != _stageDevice) |
| 287 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Stage Y 위치와 BUSY는 같은 MELSEC 장치의 입력이어야 합니다."); |
| 289 | return | 호출자에게 값 또는 제어를 반환합니다: return (values, map); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageSnapshot"]
 N0["L277 if"]
 M -->|포함| N0
 N1["L280 foreach"]
 M -->|포함| N1
 N2["L284 if"]
 N1 -->|포함| N2
 N3["L286 if"]
 N1 -->|포함| N3
 N4["L287 else"]
 N3 -->|포함| N4
 N5["L287 if"]
 N3 -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StageEvidence` · L291–306

[Drilling.Common/Interface/CPowerMeasureRun.cs:291–306](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L291-L306)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Interface.CPowerMeasureDeviceSession.StageEvidence(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>? | None | True / null |
| map | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:314–314](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L314-L314) | StageEvidence | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:317–317](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L317-L317) | StageEvidence | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:326–326](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L326-L326) | StageEvidence | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:336–336](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L336-L336) | StageEvidence | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:338–338](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L338-L338) | StageEvidence | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 296 | Interfaces.Melsec.GetCachedSnapshot | resolved | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Drilling.Common.Interface.CMelsec.GetCachedSnapshot(System.Collections.Generic.IEnumerable<string>, out System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>) · Drilling.Common/Interface/Melsec/CMelsec.cs:2594 |
| 298 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 298 | StageFeedbackIds.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 300 | map.FirstOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_MAP_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>(System.Func<Drilling.Common.Interface.ST_MELSEC_MAP_DATA, bool>) |
| 301 | values.GetValueOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>.GetValueOrDefault<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>(string) |
| 302 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 293 | try | 예외 처리 범위입니다: try |
| 295 | if | 조건에 따라 분기합니다: if (values is null &#124;&#124; map is null) |
| 296 | assignment | 값을 대상에 대입합니다: values = Interfaces.Melsec.GetCachedSnapshot(StageFeedbackIds, out map) |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.Melsec.GetCachedSnapshot(StageFeedbackIds, out map) |
| 297 | local-declaration | 지역 변수를 선언합니다: var now = DateTimeOffset.UtcNow; |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: now = DateTimeOffset.UtcNow |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(" &#124; ", StageFeedbackIds.Select(id => { var row = map.FirstOrDefault(r => r.Id == id); var sample = values.GetValueOrDefault(id); return FormattableString.Invariant($"{id}; Address={row?.Address}; Value={sampl… |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageFeedbackIds.Select(id => { var row = map.FirstOrDefault(r => r.Id == id); var sample = values.GetValueOrDefault(id); return FormattableString.Invariant($"{id}; Address={row?.Address}; Value={sample?.Value}; State={s… |
| 298 | return | 호출자에게 값 또는 제어를 반환합니다: return string.Join(" &#124; ", StageFeedbackIds.Select(id => { var row = map.FirstOrDefault(r => r.Id == id); var sample = values.GetValueOrDefault(id); return FormattableString.Invariant($"{id}; Address={row?.Address}; Value={sample?. |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.FirstOrDefault(r => r.Id == id) |
| 300 | local-declaration | 지역 변수를 선언합니다: var row = map.FirstOrDefault(r => r.Id == id); |
| 300 | variable-initializer | 변수의 초기값을 지정합니다: row = map.FirstOrDefault(r => r.Id == id) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.GetValueOrDefault(id) |
| 301 | local-declaration | 지역 변수를 선언합니다: var sample = values.GetValueOrDefault(id); |
| 301 | variable-initializer | 변수의 초기값을 지정합니다: sample = values.GetValueOrDefault(id) |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"{id}; Address={row?.Address}; Value={sample?.Value}; State={sample?.State}; SampleAt={sample?.UpdatedAt:O}; AgeMs={(sample?.UpdatedAt is { } at ? (now - at).TotalMilliseconds : (double?)null… |
| 302 | conditional-expression | 조건에 따라 결과식을 선택합니다: sample?.UpdatedAt is { } at ? (now - at).TotalMilliseconds : (double?)null |
| 302 | return | 호출자에게 값 또는 제어를 반환합니다: return FormattableString.Invariant($"{id}; Address={row?.Address}; Value={sample?.Value}; State={sample?.State}; SampleAt={sample?.UpdatedAt:O}; AgeMs={(sample?.UpdatedAt is { } at ? (now - at).TotalMilliseconds : (double?)null):F |
| 305 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 305 | return | 호출자에게 값 또는 제어를 반환합니다: return "Stage diagnostic unavailable: " + error.Message; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageEvidence"]
 N0["L293 try"]
 M -->|포함| N0
 N1["L295 if"]
 N0 -->|포함| N1
 N2["L305 catch"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureStageReady` · L308–319

[Drilling.Common/Interface/CPowerMeasureRun.cs:308–319](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L308-L319)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.Common.Interface.CPowerMeasureDeviceSession.EnsureStageReady() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L84-L84) | _session.EnsureStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:333–333](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L333-L333) | EnsureStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L463-L463) | EnsureStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:493–493](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L493-L493) | EnsureStageReady | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 310 | StageSnapshot | resolved | (System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Values, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Map) Drilling.Common.Interface.CPowerMeasureDeviceSession.StageSnapshot() · Drilling.Common/Interface/CPowerMeasureRun.cs:275 |
| 313 | values.TryGetValue | resolved · 동적 구현 선택 가능 | bool System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>.TryGetValue(string, out Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE) |
| 313 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 314 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 314 | StageEvidence | resolved | string Drilling.Common.Interface.CPowerMeasureDeviceSession.StageEvidence(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>?) · Drilling.Common/Interface/CPowerMeasureRun.cs:291 |
| 315 | Convert.ToDouble | resolved | double System.Convert.ToDouble(object?, System.IFormatProvider?) |
| 316 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 316 | id.EndsWith | resolved | bool string.EndsWith(string) |
| 316 | Math.Abs | resolved | double System.Math.Abs(double) |
| 317 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 317 | StageEvidence | resolved | string Drilling.Common.Interface.CPowerMeasureDeviceSession.StageEvidence(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>?) · Drilling.Common/Interface/CPowerMeasureRun.cs:291 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 310 | assignment | 값을 대상에 대입합니다: var (values, map) = StageSnapshot() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageSnapshot() |
| 311 | foreach | 컬렉션 요소를 순회합니다: foreach (var id in StageFeedbackIds) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.TryGetValue(id, out var sample) |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 313 | if | 조건에 따라 분기합니다: if (!values.TryGetValue(id, out var sample) &#124;&#124; !sample.IsValid &#124;&#124; sample.Value is null &#124;&#124; sample.UpdatedAt is null &#124;&#124; DateTimeOffset.Now - sample.UpdatedAt > TimeSpan.FromSeconds(2)) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Stage Y의 유효한 현재 위치/BUSY 스냅샷이 필요합니다. " + StageEvidence(values, map)) |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageEvidence(values, map) |
| 314 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Stage Y의 유효한 현재 위치/BUSY 스냅샷이 필요합니다. " + StageEvidence(values, map)); |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Convert.ToDouble(sample.Value, CultureInfo.InvariantCulture) |
| 315 | local-declaration | 지역 변수를 선언합니다: var number = Convert.ToDouble(sample.Value, CultureInfo.InvariantCulture); |
| 315 | variable-initializer | 변수의 초기값을 지정합니다: number = Convert.ToDouble(sample.Value, CultureInfo.InvariantCulture) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(number) |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: id.EndsWith("BUSY") |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(number) |
| 316 | conditional-expression | 조건에 따라 결과식을 선택합니다: id.EndsWith("BUSY") ? number != 0 : Math.Abs(number) > StageTolerance |
| 316 | if | 조건에 따라 분기합니다: if (!double.IsFinite(number) &#124;&#124; (id.EndsWith("BUSY") ? number != 0 : Math.Abs(number) > StageTolerance)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Stage Y가 0 mm에서 정지한 상태여야 합니다. {id}={number:0.####}; " + StageEvidence(values, map)) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageEvidence(values, map) |
| 317 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Stage Y가 0 mm에서 정지한 상태여야 합니다. {id}={number:0.####}; " + StageEvidence(values, map)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureStageReady"]
 N0["L311 foreach"]
 M -->|포함| N0
 N1["L313 if"]
 N0 -->|포함| N1
 N2["L316 if"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CheckStageReady` · L320–339

[Drilling.Common/Interface/CPowerMeasureRun.cs:320–339](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L320-L339)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L79-L79) | _session.CheckStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:344–344](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L344-L344) | CheckStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L350-L350) | CheckStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:428–428](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L428-L428) | CheckStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:448–448](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L448-L448) | CheckStageReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:455–455](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L455-L455) | CheckStageReady | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 322 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 323 | StageSnapshot | resolved | (System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Values, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA> Map) Drilling.Common.Interface.CPowerMeasureDeviceSession.StageSnapshot() · Drilling.Common/Interface/CPowerMeasureRun.cs:275 |
| 325 | values.GetValueOrDefault | resolved | Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE? System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>.GetValueOrDefault<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>(string) |
| 326 | new IOException | resolved | System.IO.IOException.IOException(string?) |
| 326 | StageEvidence | resolved | string Drilling.Common.Interface.CPowerMeasureDeviceSession.StageEvidence(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>?) · Drilling.Common/Interface/CPowerMeasureRun.cs:291 |
| 327 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 328 | limit.CancelAfter | resolved | void System.Threading.CancellationTokenSource.CancelAfter(int) |
| 331 | Task.WhenAll(StageFeedbackIds.Select(id => Interfaces.Melsec.RefreshCachedValueAsync(id, limit.Token))).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE[]> System.Threading.Tasks.Task<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE[]>.ConfigureAwait(bool) |
| 331 | Task.WhenAll | resolved | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE[]> System.Threading.Tasks.Task.WhenAll<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>(System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>>) |
| 331 | StageFeedbackIds.Select | resolved | System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>> System.Collections.Generic.IEnumerable<string>.Select<string, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>>(System.Func<string, System.Threading.Tasks.Task<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>>) |
| 331 | Interfaces.Melsec.RefreshCachedValueAsync | resolved | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE> Drilling.Common.Interface.CMelsec.RefreshCachedValueAsync(string, System.Threading.CancellationToken) · Drilling.Common/Interface/Melsec/CMelsec.cs:2621 |
| 332 | limit.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 333 | EnsureStageReady | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.EnsureStageReady() · Drilling.Common/Interface/CPowerMeasureRun.cs:308 |
| 336 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?, System.Exception?) |
| 336 | StageEvidence | resolved | string Drilling.Common.Interface.CPowerMeasureDeviceSession.StageEvidence(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>?) · Drilling.Common/Interface/CPowerMeasureRun.cs:291 |
| 338 | new IOException | resolved | System.IO.IOException.IOException(string?, System.Exception?) |
| 338 | StageEvidence | resolved | string Drilling.Common.Interface.CPowerMeasureDeviceSession.StageEvidence(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Interface.ST_MELSEC_CACHED_VALUE>?, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_MELSEC_MAP_DATA>?) · Drilling.Common/Interface/CPowerMeasureRun.cs:291 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 322 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 323 | assignment | 값을 대상에 대입합니다: var (values, map) = StageSnapshot() |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageSnapshot() |
| 324 | foreach | 컬렉션 요소를 순회합니다: foreach (var id in StageFeedbackIds) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: values.GetValueOrDefault(id) |
| 325 | if | 조건에 따라 분기합니다: if (values.GetValueOrDefault(id)?.State is EN_MELSEC_CACHE_STATE.Error or EN_MELSEC_CACHE_STATE.Offline) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("TPM Stage Y 입력 수신 오류: " + StageEvidence(values, map)) |
| 326 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageEvidence(values, map) |
| 326 | throw | 예외를 발생/전달합니다: throw new IOException("TPM Stage Y 입력 수신 오류: " + StageEvidence(values, map)); |
| 327 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 327 | using-declaration | 정리할 자원을 선언합니다: using var limit = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 327 | variable-initializer | 변수의 초기값을 지정합니다: limit = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.CancelAfter(TimeoutMs) |
| 329 | try | 예외 처리 범위입니다: try |
| 331 | await | 비동기 완료를 기다립니다: await Task.WhenAll(StageFeedbackIds.Select(id => Interfaces.Melsec.RefreshCachedValueAsync(id, limit.Token))).ConfigureAwait(false) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(StageFeedbackIds.Select(id => Interfaces.Melsec.RefreshCachedValueAsync(id, limit.Token))).ConfigureAwait(false) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(StageFeedbackIds.Select(id => Interfaces.Melsec.RefreshCachedValueAsync(id, limit.Token))) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageFeedbackIds.Select(id => Interfaces.Melsec.RefreshCachedValueAsync(id, limit.Token)) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.Melsec.RefreshCachedValueAsync(id, limit.Token) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.Token.ThrowIfCancellationRequested() |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureStageReady() |
| 335 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException error) when (!token.IsCancellationRequested && limit.IsCancellationRequested) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("TPM Stage Y 최신 입력 확인 시간 초과: " + StageEvidence(), error) |
| 336 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageEvidence() |
| 336 | throw | 예외를 발생/전달합니다: throw new TimeoutException("TPM Stage Y 최신 입력 확인 시간 초과: " + StageEvidence(), error); |
| 337 | catch | 지정 예외를 처리합니다: catch (IOException error) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new IOException("TPM Stage Y 최신 입력 확인 실패: " + StageEvidence(), error) |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StageEvidence() |
| 338 | throw | 예외를 발생/전달합니다: throw new IOException("TPM Stage Y 최신 입력 확인 실패: " + StageEvidence(), error); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CheckStageReady"]
 N0["L324 foreach"]
 M -->|포함| N0
 N1["L325 if"]
 N0 -->|포함| N1
 N2["L329 try"]
 M -->|포함| N2
 N3["L335 catch"]
 N2 -->|포함| N3
 N4["L337 catch"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MaintainStageFeedback` · L340–347

[Drilling.Common/Interface/CPowerMeasureRun.cs:340–347](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L340-L347)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.MaintainStageFeedback(System.Threading.CancellationToken) |
| 접근/수식자 | Internal / internal, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L92-L92) | _session.MaintainStageFeedback | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 344 | CheckStageReady(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 344 | CheckStageReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:320 |
| 345 | Task.Delay(100, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 345 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 342 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 344 | await | 비동기 완료를 기다립니다: await CheckStageReady(token).ConfigureAwait(false) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token).ConfigureAwait(false) |
| 344 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token) |
| 345 | await | 비동기 완료를 기다립니다: await Task.Delay(100, token).ConfigureAwait(false) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(100, token).ConfigureAwait(false) |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(100, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MaintainStageFeedback"]
 N0["L342 while"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `PrepareAll` · L348–410

[Drilling.Common/Interface/CPowerMeasureRun.cs:348–410](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L348-L410)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.PrepareAll(System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L66-L66) | _session.PrepareAll | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 350 | CheckStageReady(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 350 | CheckStageReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:320 |
| 351 | manager.PowerMeasure.GetSnapshot | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT Drilling.Common.Interface.CPowerMeasureService.GetSnapshot() · Drilling.Common/Interface/CPowerMeasureService.cs:13 |
| 351 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 352 | targets.Select(t => t.HeadNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 352 | targets.Select(t => t.HeadNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 352 | targets.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>) |
| 352 | targets.Select(t => t.PowerMeterNo).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<int>.Count<int>() |
| 352 | targets.Select(t => t.PowerMeterNo).Distinct | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<int>.Distinct<int>() |
| 352 | targets.Select | resolved | System.Collections.Generic.IEnumerable<int> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, int>) |
| 353 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 354 | manager.Setting().LoadSection | candidate | OverloadResolutionFailure |
| 354 | manager.Setting | resolved | Drilling.Common.Managers.CSettingManager Drilling.Common.Managers.CManager.Setting() · Drilling.Common/Managers/CManager.cs:336 |
| 355 | recipe.Parameters.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, string> System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_PARAMETER>.ToDictionary<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string, string>(System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Func<Drilling.Common.Managers.ST_RECIPE_PARAMETER, string>, System.Collections.Generic.IEqualityComparer<string>?) |
| 358 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 359 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 361 | CScannerAxisConfiguration.IsHeadEnabled | resolved | bool Drilling.Common.Automation.CScannerAxisConfiguration.IsHeadEnabled(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:184 |
| 361 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 362 | Connected | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:270 |
| 362 | Connected | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:270 |
| 363 | CScannerAxisConfiguration.BuildAxisDefinitions | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> Drilling.Common.Automation.CScannerAxisConfiguration.BuildAxisDefinitions(System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>, int) · Drilling.Common/Automation/CScannerAxisConfiguration.cs:31 |
| 364 | axes.FirstOrDefault | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.FirstOrDefault<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, bool>) |
| 364 | axes.FirstOrDefault | resolved | Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.FirstOrDefault<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, bool>) |
| 365 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 365 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 366 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 367 | Automation.IsSimul | resolved | bool Drilling.Common.Automation.CAutomationManager.IsSimul(int) · Drilling.Common/Automation/CAutomationManager.cs:63 |
| 367 | Automation.IsConnect | resolved | bool Drilling.Common.Automation.CAutomationManager.IsConnect(int) · Drilling.Common/Automation/CAutomationManager.cs:58 |
| 367 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 368 | int.Parse | resolved | int int.Parse(string, System.IFormatProvider?) |
| 368 | settings.Single | resolved | Drilling.Common.Managers.ST_SYSTEM_PARAMETER System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>.Single<Drilling.Common.Managers.ST_SYSTEM_PARAMETER>(System.Func<Drilling.Common.Managers.ST_SYSTEM_PARAMETER, bool>) |
| 369 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 370 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 370 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 372 | parameters.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<string, string>.TryGetValue(string, out string) |
| 372 | double.Parse | resolved | double double.Parse(string, System.IFormatProvider?) |
| 373 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 373 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 374 | _routes.Add | resolved | void System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>.Add(int, Drilling.Common.Interface.CPowerMeasureDeviceSession.Route) |
| 374 | new | resolved | Drilling.Common.Interface.CPowerMeasureDeviceSession.Route.Route(Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, int, double, double) · Drilling.Common/Interface/CPowerMeasureRun.cs:255 |
| 374 | _attenuators.Add | resolved | void System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAttenuatorPositioningService>.Add(int, Drilling.Common.Interface.CAttenuatorPositioningService) |
| 374 | new | resolved | Drilling.Common.Interface.CAttenuatorPositioningService.CAttenuatorPositioningService(Drilling.Common.Interface.CInterfaceManager) · Drilling.Common/Interface/CInterfaceManager.cs:2314 |
| 375 | Interfaces.SetPowerMeterSimulationAttenuator | resolved | void Drilling.Common.Interface.CInterfaceManager.SetPowerMeterSimulationAttenuator(int, int) · Drilling.Common/Interface/CInterfaceManager.cs:1514 |
| 377 | _routes.Values.GroupBy(r => (r.X.AutomationNo, r.Task)).Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int AutomationNo, int Task), Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>>.Any<System.Linq.IGrouping<(int AutomationNo, int Task), Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>>(System.Func<System.Linq.IGrouping<(int AutomationNo, int Task), Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>, bool>) |
| 377 | _routes.Values.GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int AutomationNo, int Task), Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>.GroupBy<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route, (int AutomationNo, int Task)>(System.Func<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route, (int AutomationNo, int Task)>) |
| 377 | g.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>.Count<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>() |
| 377 | _routes.Values.SelectMany(r => new[] { r.X, r.Y }).GroupBy(a => (a.AutomationNo, a.AxisReference.ToUpperInvariant())).Any | resolved | bool System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int AutomationNo, string), Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>>.Any<System.Linq.IGrouping<(int AutomationNo, string), Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>>(System.Func<System.Linq.IGrouping<(int AutomationNo, string), Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>, bool>) |
| 377 | _routes.Values.SelectMany(r => new[] { r.X, r.Y }).GroupBy | resolved | System.Collections.Generic.IEnumerable<System.Linq.IGrouping<(int AutomationNo, string), Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>> System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.GroupBy<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, (int AutomationNo, string)>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, (int AutomationNo, string)>) |
| 377 | _routes.Values.SelectMany | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>.SelectMany<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route, Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>(System.Func<Drilling.Common.Interface.CPowerMeasureDeviceSession.Route, System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>>) |
| 377 | a.AxisReference.ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 377 | g.Count | resolved | int System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Count<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>() |
| 378 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 379 | Interfaces.StageReviewSequences.Open | resolved | Drilling.Common.Station.CStageReviewSequences.Session Drilling.Common.Station.CStageReviewSequences.Open(int, System.Func<bool>?, bool, bool) · Drilling.Common/Station/CStageReviewSequences.cs:176 |
| 380 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 380 | limit.CancelAfter | resolved | void System.Threading.CancellationTokenSource.CancelAfter(int) |
| 384 | Task.WhenAll(targets.Select(async target => { var route = _routes[target.HeadNo]; while (true) { limit.Token.ThrowIfCancellationRequested(); var status = Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationNo); if (status.IsFresh(TimeSpan.FromSeconds(2)) && status.Value is { } value) { var parts = value.Split(':'); if (parts.Length < 4… | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 384 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task>) |
| 384 | targets.Select | resolved | System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task>) |
| 389 | limit.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 390 | Automation.StatusSnapshots.GetTask | resolved | Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<string> Drilling.Common.Automation.CAutomationStatusSnapshotService.GetTask(int, int) · Drilling.Common/Automation/CAutomationStatusSnapshotService.cs:44 |
| 391 | status.IsFresh | resolved | bool Drilling.Common.Automation.ST_AUTOMATION_STATUS_SNAPSHOT<string>.IsFresh(System.TimeSpan) · Drilling.Common/Automation/CAutomationStatusSnapshotService.cs:399 |
| 391 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 393 | value.Split | resolved | string[] string.Split(char, System.StringSplitOptions) |
| 394 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 397 | Task.Delay(50, limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 397 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 399 | GetAttenuatorPosition(target, limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<double> System.Threading.Tasks.Task<double>.ConfigureAwait(bool) |
| 399 | GetAttenuatorPosition | resolved | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureDeviceSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:429 |
| 400 | WaitLaserReady(target.HeadNo, limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 400 | WaitLaserReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.WaitLaserReady(int, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:411 |
| 402 | Task.WhenAll(targets.Select(async target => { var r = _routes[target.HeadNo]; await Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false); await new CAutomationPositioningService(Automation).MoveAndWait(new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($… | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 402 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task>) |
| 402 | targets.Select | resolved | System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task>) |
| 405 | Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 405 | Automation.ConfigurePowerMeasurement | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task Drilling.Common.Automation.CAutomationManager.ConfigurePowerMeasurement(string, double, int, int, System.Threading.CancellationToken) · Drilling.Common/Automation/CAutomationManager.cs:563 |
| 406 | new CAutomationPositioningService(Automation).MoveAndWait(new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExtendedStatus, 0, r.Speed)).ToArray(), limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 406 | new CAutomationPositioningService(Automation).MoveAndWait | resolved | System.Threading.Tasks.Task Drilling.Common.Automation.CAutomationPositioningService.MoveAndWait(System.Collections.Generic.IReadOnlyList<Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET>, System.Threading.CancellationToken) · Drilling.Common/Automation/CAutomationManager.cs:1586 |
| 406 | new CAutomationPositioningService | resolved | Drilling.Common.Automation.CAutomationPositioningService.CAutomationPositioningService(Drilling.Common.Automation.CAutomationManager) · Drilling.Common/Automation/CAutomationManager.cs:1584 |
| 406 | new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExtendedStatus, 0, r.Speed)).ToArray | resolved | Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET[] System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET>.ToArray<Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET>() |
| 406 | new[] { r.X, r.Y }.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET> System.Collections.Generic.IEnumerable<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING>.Select<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET>(System.Func<Drilling.Common.Automation.ST_SCANNER_AXIS_SETTING, Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET>) |
| 406 | new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET | resolved | Drilling.Common.Automation.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET.ST_AUTOMATION_ABSOLUTE_MOVE_TARGET(string, int, string, int, bool, double, double) · Drilling.Common/Automation/CAutomationManager.cs:1582 |
| 409 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 350 | await | 비동기 완료를 기다립니다: await CheckStageReady(token).ConfigureAwait(false) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token).ConfigureAwait(false) |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token) |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.PowerMeasure.GetSnapshot() |
| 351 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("PowerMeasure가 이미 실행 중입니다.") |
| 351 | if | 조건에 따라 분기합니다: if (manager.PowerMeasure.GetSnapshot().IsRunning) |
| 351 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("PowerMeasure가 이미 실행 중입니다."); |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(t => t.HeadNo).Distinct().Count() |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(t => t.HeadNo).Distinct() |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(t => t.HeadNo) |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(t => t.PowerMeterNo).Distinct().Count() |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(t => t.PowerMeterNo).Distinct() |
| 352 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(t => t.PowerMeterNo) |
| 352 | if | 조건에 따라 분기합니다: if (targets.Count == 0 &#124;&#124; targets.Select(t => t.HeadNo).Distinct().Count() != targets.Count &#124;&#124; targets.Select(t => t.PowerMeterNo).Distinct().Count() != targets.Count) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("중복 없는 Head 및 전용 센서가 필요합니다.") |
| 353 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("중복 없는 Head 및 전용 센서가 필요합니다."); |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Setting().LoadSection(EN_SETTING_TAB.Option) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: manager.Setting() |
| 354 | local-declaration | 지역 변수를 선언합니다: var settings = manager.Setting().LoadSection(EN_SETTING_TAB.Option); |
| 354 | variable-initializer | 변수의 초기값을 지정합니다: settings = manager.Setting().LoadSection(EN_SETTING_TAB.Option) |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipe.Parameters.ToDictionary(p => p.Key, p => p.Value, StringComparer.OrdinalIgnoreCase) |
| 355 | local-declaration | 지역 변수를 선언합니다: var parameters = recipe.Parameters.ToDictionary(p => p.Key, p => p.Value, StringComparer.OrdinalIgnoreCase); |
| 355 | variable-initializer | 변수의 초기값을 지정합니다: parameters = recipe.Parameters.ToDictionary(p => p.Key, p => p.Value, StringComparer.OrdinalIgnoreCase) |
| 356 | foreach | 컬렉션 요소를 순회합니다: foreach (var target in targets) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(target.TargetPower) |
| 358 | if | 조건에 따라 분기합니다: if (target.HeadNo is < 1 or > 8 &#124;&#124; target.PowerMeterNo != target.HeadNo - 1 &#124;&#124; !double.IsFinite(target.TargetPower) &#124;&#124; target.TargetPower <= 0) |
| 359 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Head별 전용 PowerMeter 및 목표 W를 확인해 주세요.") |
| 359 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Head별 전용 PowerMeter 및 목표 W를 확인해 주세요."); |
| 360 | local-declaration | 지역 변수를 선언합니다: var head = target.HeadNo; |
| 360 | variable-initializer | 변수의 초기값을 지정합니다: head = target.HeadNo |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisConfiguration.IsHeadEnabled(settings, head) |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00}: Head USE가 필요합니다.") |
| 361 | if | 조건에 따라 분기합니다: if (!CScannerAxisConfiguration.IsHeadEnabled(settings, head)) |
| 361 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00}: Head USE가 필요합니다."); |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connected(EN_EQP_MODULE.PowerMeter, target.PowerMeterNo) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connected(EN_EQP_MODULE.Attenuator, head - 1) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisConfiguration.BuildAxisDefinitions(settings, head) |
| 363 | local-declaration | 지역 변수를 선언합니다: var axes = CScannerAxisConfiguration.BuildAxisDefinitions(settings, head); |
| 363 | variable-initializer | 변수의 초기값을 지정합니다: axes = CScannerAxisConfiguration.BuildAxisDefinitions(settings, head) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.FirstOrDefault(a => a.AxisName == "X") |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axes.FirstOrDefault(a => a.AxisName == "Y") |
| 364 | local-declaration | 지역 변수를 선언합니다: var x = axes.FirstOrDefault(a => a.AxisName == "X"); |
| 364 | local-declaration | 지역 변수를 선언합니다: var y = axes.FirstOrDefault(a => a.AxisName == "Y"); |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: x = axes.FirstOrDefault(a => a.AxisName == "X") |
| 364 | variable-initializer | 변수의 초기값을 지정합니다: y = axes.FirstOrDefault(a => a.AxisName == "Y") |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(x.AxisReference) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(y.AxisReference) |
| 365 | if | 조건에 따라 분기합니다: if (!x.IsUsed &#124;&#124; !y.IsUsed &#124;&#124; string.IsNullOrWhiteSpace(x.AxisReference) &#124;&#124; string.IsNullOrWhiteSpace(y.AxisReference) &#124;&#124; x.ConfigurationError.Length > 0 &#124;&#124; y.ConfigurationError.Length > 0) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00}: Scanner X/Y 설정을 확인해 주세요.") |
| 366 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00}: Scanner X/Y 설정을 확인해 주세요."); |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.IsSimul(x.AutomationNo) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.IsConnect(x.AutomationNo) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"Automation {x.AutomationNo}: OFFLINE") |
| 367 | if | 조건에 따라 분기합니다: if (!Automation.IsSimul(x.AutomationNo) && !Automation.IsConnect(x.AutomationNo)) |
| 367 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"Automation {x.AutomationNo}: OFFLINE"); |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: int.Parse(settings.Single(p => p.Key == $"H{head:00}_AUTOMATION_TASK_NO").Value, CultureInfo.InvariantCulture) |
| 368 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: settings.Single(p => p.Key == $"H{head:00}_AUTOMATION_TASK_NO") |
| 368 | local-declaration | 지역 변수를 선언합니다: int task = int.Parse(settings.Single(p => p.Key == $"H{head:00}_AUTOMATION_TASK_NO").Value, CultureInfo.InvariantCulture); |
| 368 | variable-initializer | 변수의 초기값을 지정합니다: task = int.Parse(settings.Single(p => p.Key == $"H{head:00}_AUTOMATION_TASK_NO").Value, CultureInfo.InvariantCulture) |
| 369 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(parameters[$"H{head:00}_LASER_FREQUENCY"], CultureInfo.InvariantCulture) |
| 369 | local-declaration | 지역 변수를 선언합니다: var freq = double.Parse(parameters[$"H{head:00}_LASER_FREQUENCY"], CultureInfo.InvariantCulture); |
| 369 | variable-initializer | 변수의 초기값을 지정합니다: freq = double.Parse(parameters[$"H{head:00}_LASER_FREQUENCY"], CultureInfo.InvariantCulture) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(freq) |
| 370 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00}: Recipe Frequency 오류") |
| 370 | if | 조건에 따라 분기합니다: if (!double.IsFinite(freq) &#124;&#124; freq <= 0) |
| 370 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00}: Recipe Frequency 오류"); |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: parameters.TryGetValue($"H{head:00}_SCANNER_JUMP_SPEED", out var speedText) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.Parse(speedText, CultureInfo.InvariantCulture) |
| 372 | conditional-expression | 조건에 따라 결과식을 선택합니다: parameters.TryGetValue($"H{head:00}_SCANNER_JUMP_SPEED", out var speedText) ? double.Parse(speedText, CultureInfo.InvariantCulture) : 1500 |
| 372 | local-declaration | 지역 변수를 선언합니다: var speed = parameters.TryGetValue($"H{head:00}_SCANNER_JUMP_SPEED", out var speedText) ? double.Parse(speedText, CultureInfo.InvariantCulture) : 1500; |
| 372 | variable-initializer | 변수의 초기값을 지정합니다: speed = parameters.TryGetValue($"H{head:00}_SCANNER_JUMP_SPEED", out var speedText) ? double.Parse(speedText, CultureInfo.InvariantCulture) : 1500 |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00}: Jump Speed 오류") |
| 373 | if | 조건에 따라 분기합니다: if (!double.IsFinite(speed) &#124;&#124; speed <= 0) |
| 373 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00}: Jump Speed 오류"); |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _routes.Add(head, new(x, y, task, freq, speed)) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(x, y, task, freq, speed) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _attenuators.Add(head, new(Interfaces)) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Interfaces) |
| 375 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.SetPowerMeterSimulationAttenuator(target.PowerMeterNo, head - 1) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _routes.Values.GroupBy(r => (r.X.AutomationNo, r.Task)).Any(g => g.Count() > 1) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _routes.Values.GroupBy(r => (r.X.AutomationNo, r.Task)) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Count() |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _routes.Values.SelectMany(r => new[] { r.X, r.Y }).GroupBy(a => (a.AutomationNo, a.AxisReference.ToUpperInvariant())).Any(g => g.Count() > 1) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _routes.Values.SelectMany(r => new[] { r.X, r.Y }).GroupBy(a => (a.AutomationNo, a.AxisReference.ToUpperInvariant())) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _routes.Values.SelectMany(r => new[] { r.X, r.Y }) |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: a.AxisReference.ToUpperInvariant() |
| 377 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: g.Count() |
| 377 | if | 조건에 따라 분기합니다: if (_routes.Values.GroupBy(r => (r.X.AutomationNo, r.Task)).Any(g => g.Count() > 1) &#124;&#124; _routes.Values.SelectMany(r => new[] { r.X, r.Y }).GroupBy(a => (a.AutomationNo, a.AxisReference.ToUpperInvariant())).Any(g => g.Count() …) |
| 378 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Head 간 Automation Task 또는 Scanner 축이 중복되었습니다.") |
| 378 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Head 간 Automation Task 또는 Scanner 축이 중복되었습니다."); |
| 379 | assignment | 값을 대상에 대입합니다: _stage = Interfaces.StageReviewSequences.Open(_stageDevice) |
| 379 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.StageReviewSequences.Open(_stageDevice) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 380 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.CancelAfter(TimeoutMs) |
| 380 | using-declaration | 정리할 자원을 선언합니다: using var limit = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 380 | variable-initializer | 변수의 초기값을 지정합니다: limit = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 381 | try | 예외 처리 범위입니다: try |
| 384 | await | 비동기 완료를 기다립니다: await Task.WhenAll(targets.Select(async target => { var route = _routes[target.HeadNo]; while (true) { limit.Token.ThrowIfCancellationRequested(); var status = Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationNo);  |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(async target => { var route = _routes[target.HeadNo]; while (true) { limit.Token.ThrowIfCancellationRequested(); var status = Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationN… |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(async target => { var route = _routes[target.HeadNo]; while (true) { limit.Token.ThrowIfCancellationRequested(); var status = Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationN… |
| 384 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(async target => { var route = _routes[target.HeadNo]; while (true) { limit.Token.ThrowIfCancellationRequested(); var status = Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationNo); if (statu… |
| 386 | local-declaration | 지역 변수를 선언합니다: var route = _routes[target.HeadNo]; |
| 386 | variable-initializer | 변수의 초기값을 지정합니다: route = _routes[target.HeadNo] |
| 387 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.Token.ThrowIfCancellationRequested() |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationNo) |
| 390 | local-declaration | 지역 변수를 선언합니다: var status = Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationNo); |
| 390 | variable-initializer | 변수의 초기값을 지정합니다: status = Automation.StatusSnapshots.GetTask(route.Task, route.X.AutomationNo) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: status.IsFresh(TimeSpan.FromSeconds(2)) |
| 391 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 391 | if | 조건에 따라 분기합니다: if (status.IsFresh(TimeSpan.FromSeconds(2)) && status.Value is { } value) |
| 393 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Split(':') |
| 393 | local-declaration | 지역 변수를 선언합니다: var parts = value.Split(':'); |
| 393 | variable-initializer | 변수의 초기값을 지정합니다: parts = value.Split(':') |
| 394 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {target.HeadNo:00}: Task 실행 중 또는 오류 ({value})") |
| 394 | if | 조건에 따라 분기합니다: if (parts.Length < 4 &#124;&#124; parts[0] != "OK" &#124;&#124; parts[3] is not ("Idle" or "Stopped" or "ProgramComplete" or "QueueComplete")) |
| 394 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {target.HeadNo:00}: Task 실행 중 또는 오류 ({value})"); |
| 395 | break | 해당 반복/분기 구간을 종료합니다: break; |
| 397 | await | 비동기 완료를 기다립니다: await Task.Delay(50, limit.Token).ConfigureAwait(false) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(50, limit.Token).ConfigureAwait(false) |
| 397 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(50, limit.Token) |
| 399 | await | 비동기 완료를 기다립니다: await GetAttenuatorPosition(target, limit.Token).ConfigureAwait(false) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAttenuatorPosition(target, limit.Token).ConfigureAwait(false) |
| 399 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: GetAttenuatorPosition(target, limit.Token) |
| 400 | await | 비동기 완료를 기다립니다: await WaitLaserReady(target.HeadNo, limit.Token).ConfigureAwait(false) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitLaserReady(target.HeadNo, limit.Token).ConfigureAwait(false) |
| 400 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitLaserReady(target.HeadNo, limit.Token) |
| 402 | await | 비동기 완료를 기다립니다: await Task.WhenAll(targets.Select(async target => { var r = _routes[target.HeadNo]; await Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false); await new |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(async target => { var r = _routes[target.HeadNo]; await Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false); await… |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(async target => { var r = _routes[target.HeadNo]; await Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false); await… |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(async target => { var r = _routes[target.HeadNo]; await Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false); await new CAutomat… |
| 404 | local-declaration | 지역 변수를 선언합니다: var r = _routes[target.HeadNo]; |
| 404 | variable-initializer | 변수의 초기값을 지정합니다: r = _routes[target.HeadNo] |
| 405 | await | 비동기 완료를 기다립니다: await Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false) |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false) |
| 405 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.ConfigurePowerMeasurement(r.X.AxisReference, r.Frequency, r.Task, r.X.AutomationNo, limit.Token) |
| 406 | await | 비동기 완료를 기다립니다: await new CAutomationPositioningService(Automation).MoveAndWait(new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExtende |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutomationPositioningService(Automation).MoveAndWait(new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExt… |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutomationPositioningService(Automation).MoveAndWait(new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExt… |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CAutomationPositioningService(Automation) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExtendedStatus, 0, r.Speed)).ToArray() |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[] { r.X, r.Y }.Select(a => new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExtendedStatus, 0, r.Speed)) |
| 406 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_AUTOMATION_ABSOLUTE_MOVE_TARGET($"HEAD {target.HeadNo:00} {a.AxisName}", a.AutomationNo, a.AxisReference, a.AioNo, a.ReadExtendedStatus, 0, r.Speed) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("PowerMeasure 장치 준비 시간 초과") |
| 409 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (!token.IsCancellationRequested) |
| 409 | throw | 예외를 발생/전달합니다: throw new TimeoutException("PowerMeasure 장치 준비 시간 초과"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["PrepareAll"]
 N0["L351 if"]
 M -->|포함| N0
 N1["L352 if"]
 M -->|포함| N1
 N2["L356 foreach"]
 M -->|포함| N2
 N3["L358 if"]
 N2 -->|포함| N3
 N4["L361 if"]
 N2 -->|포함| N4
 N5["L365 if"]
 N2 -->|포함| N5
 N6["L367 if"]
 N2 -->|포함| N6
 N7["L370 if"]
 N2 -->|포함| N7
 N8["L373 if"]
 N2 -->|포함| N8
 N9["L377 if"]
 M -->|포함| N9
 N10["L381 try"]
 M -->|포함| N10
 N11["L387 while"]
 N10 -->|포함| N11
 N12["L391 if"]
 N11 -->|포함| N12
 N13["L394 if"]
 N12 -->|포함| N13
 N14["L409 catch"]
 N10 -->|포함| N14
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `WaitLaserReady` · L411–427

[Drilling.Common/Interface/CPowerMeasureRun.cs:411–427](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L411-L427)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.WaitLaserReady(int, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| head | int | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:400–400](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L400-L400) | WaitLaserReady | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:457–457](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L457-L457) | WaitLaserReady | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 413 | Interfaces.GetInterfaceList | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_INTERFACE_DATA> Drilling.Common.Interface.CInterfaceManager.GetInterfaceList(Drilling.Common.Interface.EN_EQP_MODULE?) · Drilling.Common/Interface/CInterfaceManager.cs:496 |
| 414 | lasers.FirstOrDefault | resolved | Drilling.Common.Interface.ST_INTERFACE_DATA? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_INTERFACE_DATA>.FirstOrDefault<Drilling.Common.Interface.ST_INTERFACE_DATA>(System.Func<Drilling.Common.Interface.ST_INTERFACE_DATA, bool>) |
| 414 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 415 | Connected | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:270 |
| 418 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 419 | Interfaces.OpticSnapshots.GetLaser | resolved | Drilling.Common.Interface.ST_SHARED_DEVICE_SNAPSHOT<Drilling.Common.Interface.ST_LASER_STATUS> Drilling.Common.Interface.COpticStatusSnapshotService.GetLaser(int) · Drilling.Common/Interface/CInterfaceManager.cs:3517 |
| 420 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 422 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 425 | Task.Delay(50, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 425 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 413 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.GetInterfaceList(EN_EQP_MODULE.TalonLaser) |
| 413 | local-declaration | 지역 변수를 선언합니다: var lasers = Interfaces.GetInterfaceList(EN_EQP_MODULE.TalonLaser); |
| 413 | variable-initializer | 변수의 초기값을 지정합니다: lasers = Interfaces.GetInterfaceList(EN_EQP_MODULE.TalonLaser) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: lasers.FirstOrDefault(d => d.Number == head - 1) |
| 414 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00}: Laser 설정이 없습니다.") |
| 414 | conditional-expression | 조건에 따라 결과식을 선택합니다: lasers.Count == 1 ? lasers[0] : null |
| 414 | local-declaration | 지역 변수를 선언합니다: var laser = lasers.FirstOrDefault(d => d.Number == head - 1) ?? (lasers.Count == 1 ? lasers[0] : null) ?? throw new InvalidOperationException($"HEAD {head:00}: Laser 설정이 없습니다."); |
| 414 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00}: Laser 설정이 없습니다.") |
| 414 | variable-initializer | 변수의 초기값을 지정합니다: laser = lasers.FirstOrDefault(d => d.Number == head - 1) ?? (lasers.Count == 1 ? lasers[0] : null) ?? throw new InvalidOperationException($"HEAD {head:00}: Laser 설정이 없습니다.") |
| 415 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connected(EN_EQP_MODULE.TalonLaser, laser.Number) |
| 416 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 418 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 419 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.OpticSnapshots.GetLaser(laser.Number) |
| 419 | local-declaration | 지역 변수를 선언합니다: var snapshot = Interfaces.OpticSnapshots.GetLaser(laser.Number); |
| 419 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = Interfaces.OpticSnapshots.GetLaser(laser.Number) |
| 420 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 420 | if | 조건에 따라 분기합니다: if (snapshot.State == "OK" && snapshot.Value is { } value && DateTimeOffset.Now - snapshot.UpdatedAt <= TimeSpan.FromSeconds(2)) |
| 422 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {head:00}: Laser ON / Gate ON / Shutter OPEN이 필요합니다.") |
| 422 | if | 조건에 따라 분기합니다: if (!value.PowerOn &#124;&#124; !value.GateOn &#124;&#124; !value.ShutterOpen) |
| 422 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {head:00}: Laser ON / Gate ON / Shutter OPEN이 필요합니다."); |
| 423 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 425 | await | 비동기 완료를 기다립니다: await Task.Delay(50, token).ConfigureAwait(false) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(50, token).ConfigureAwait(false) |
| 425 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(50, token) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["WaitLaserReady"]
 N0["L416 while"]
 M -->|포함| N0
 N1["L420 if"]
 N0 -->|포함| N1
 N2["L422 if"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Prepare` · L428–428

[Drilling.Common/Interface/CPowerMeasureRun.cs:428–428](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L428-L428)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.Prepare(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 428 | CheckStageReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:320 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 428 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GetAttenuatorPosition` · L429–444

[Drilling.Common/Interface/CPowerMeasureRun.cs:429–444](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L429-L444)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureDeviceSession.GetAttenuatorPosition(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:399–399](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L399-L399) | GetAttenuatorPosition | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 431 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 432 | limit.CancelAfter | resolved | void System.Threading.CancellationTokenSource.CancelAfter(int) |
| 437 | limit.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 437 | Connected | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:270 |
| 438 | Interfaces.AttenuatorSnapshots.GetSnapshot | resolved | Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT Drilling.Common.Interface.CAttenuatorStatusSnapshotService.GetSnapshot(int) · Drilling.Common/Interface/CInterfaceManager.cs:2662 |
| 439 | snapshot.IsFresh | resolved | bool Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT.IsFresh(System.TimeSpan) · Drilling.Common/Interface/CInterfaceManager.cs:2606 |
| 439 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 439 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 440 | Task.Delay(50, limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 440 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 443 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 431 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 431 | using-declaration | 정리할 자원을 선언합니다: using var limit = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 431 | variable-initializer | 변수의 초기값을 지정합니다: limit = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 432 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.CancelAfter(TimeoutMs) |
| 433 | try | 예외 처리 범위입니다: try |
| 435 | while | 조건을 먼저 확인하며 반복합니다: while (true) |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.Token.ThrowIfCancellationRequested() |
| 437 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connected(EN_EQP_MODULE.Attenuator, target.HeadNo - 1) |
| 438 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.AttenuatorSnapshots.GetSnapshot(target.HeadNo - 1) |
| 438 | local-declaration | 지역 변수를 선언합니다: var snapshot = Interfaces.AttenuatorSnapshots.GetSnapshot(target.HeadNo - 1); |
| 438 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = Interfaces.AttenuatorSnapshots.GetSnapshot(target.HeadNo - 1) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.IsFresh(TimeSpan.FromSeconds(2)) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 439 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value.CurrentPosition) |
| 439 | if | 조건에 따라 분기합니다: if (snapshot.IsFresh(TimeSpan.FromSeconds(2)) && snapshot.Value is { CommOk: true } value && snapshot.IsInPosition && double.IsFinite(value.CurrentPosition)) |
| 439 | return | 호출자에게 값 또는 제어를 반환합니다: return value.CurrentPosition; |
| 440 | await | 비동기 완료를 기다립니다: await Task.Delay(50, limit.Token).ConfigureAwait(false) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(50, limit.Token).ConfigureAwait(false) |
| 440 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(50, limit.Token) |
| 443 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"HEAD {target.HeadNo:00}: ATT 현재 위치 스냅샷 확인 시간 초과") |
| 443 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (!token.IsCancellationRequested) |
| 443 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"HEAD {target.HeadNo:00}: ATT 현재 위치 스냅샷 확인 시간 초과"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GetAttenuatorPosition"]
 N0["L433 try"]
 M -->|포함| N0
 N1["L435 while"]
 N0 -->|포함| N1
 N2["L439 if"]
 N1 -->|포함| N2
 N3["L443 catch"]
 N0 -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `MoveAttenuator` · L445–452

[Drilling.Common/Interface/CPowerMeasureRun.cs:445–452](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L445-L452)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.MoveAttenuator(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, double, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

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
| 447 | EndMeasurement(target).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 447 | EndMeasurement | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) · Drilling.Common/Interface/CPowerMeasureRun.cs:472 |
| 448 | CheckStageReady(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 448 | CheckStageReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:320 |
| 449 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 449 | limit.CancelAfter | resolved | void System.Threading.CancellationTokenSource.CancelAfter(int) |
| 450 | _attenuators[target.HeadNo].MoveAndWaitAsync([new(target.HeadNo, angle)], limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 450 | _attenuators[target.HeadNo].MoveAndWaitAsync | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CAttenuatorPositioningService.MoveAndWaitAsync(System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_ATTENUATOR_MOVE_TARGET>, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:2355 |
| 450 | new | resolved | Drilling.Common.Interface.ST_ATTENUATOR_MOVE_TARGET.ST_ATTENUATOR_MOVE_TARGET(int, double) · Drilling.Common/Interface/CInterfaceManager.cs:2299 |
| 451 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 447 | await | 비동기 완료를 기다립니다: await EndMeasurement(target).ConfigureAwait(false) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EndMeasurement(target).ConfigureAwait(false) |
| 447 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EndMeasurement(target) |
| 448 | await | 비동기 완료를 기다립니다: await CheckStageReady(token).ConfigureAwait(false) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token).ConfigureAwait(false) |
| 448 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 449 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.CancelAfter(TimeoutMs) |
| 449 | using-declaration | 정리할 자원을 선언합니다: using var limit = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 449 | variable-initializer | 변수의 초기값을 지정합니다: limit = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 450 | await | 비동기 완료를 기다립니다: await _attenuators[target.HeadNo].MoveAndWaitAsync([new(target.HeadNo, angle)], limit.Token).ConfigureAwait(false) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _attenuators[target.HeadNo].MoveAndWaitAsync([new(target.HeadNo, angle)], limit.Token).ConfigureAwait(false) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _attenuators[target.HeadNo].MoveAndWaitAsync([new(target.HeadNo, angle)], limit.Token) |
| 450 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(target.HeadNo, angle) |
| 450 | try | 예외 처리 범위입니다: try |
| 451 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException($"HEAD {target.HeadNo:00}: ATT 이동 시간 초과") |
| 451 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (!token.IsCancellationRequested) |
| 451 | throw | 예외를 발생/전달합니다: throw new TimeoutException($"HEAD {target.HeadNo:00}: ATT 이동 시간 초과"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["MoveAttenuator"]
 N0["L450 try"]
 M -->|포함| N0
 N1["L451 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `BeginMeasurement` · L453–471

[Drilling.Common/Interface/CPowerMeasureRun.cs:453–471](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L453-L471)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.BeginMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 455 | CheckStageReady(token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 455 | CheckStageReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.CheckStageReady(System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:320 |
| 455 | Connected | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:270 |
| 456 | CancellationTokenSource.CreateLinkedTokenSource | resolved | System.Threading.CancellationTokenSource System.Threading.CancellationTokenSource.CreateLinkedTokenSource(System.Threading.CancellationToken) |
| 456 | limit.CancelAfter | resolved | void System.Threading.CancellationTokenSource.CancelAfter(int) |
| 457 | WaitLaserReady(target.HeadNo, limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 457 | WaitLaserReady | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.WaitLaserReady(int, System.Threading.CancellationToken) · Drilling.Common/Interface/CPowerMeasureRun.cs:411 |
| 459 | _emissionGate.WaitAsync(limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 459 | _emissionGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 463 | EnsureStageReady | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.EnsureStageReady() · Drilling.Common/Interface/CPowerMeasureRun.cs:308 |
| 465 | _emitting.TryAdd | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<int, byte>.TryAdd(int, byte) |
| 466 | Automation.SetGalvoLaserOutput(r.X.AxisReference, true, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 466 | Automation.SetGalvoLaserOutput | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Automation.CAutomationManager.SetGalvoLaserOutput(string, bool, int, int, System.Threading.CancellationToken) · Drilling.Common/Automation/CAutomationManager.cs:552 |
| 468 | Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 1, limit.Token), limit.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 468 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 468 | Interfaces.Melsec.WriteWord | resolved | void Drilling.Common.Interface.CMelsec.WriteWord(string, double, System.Threading.CancellationToken) · Drilling.Common/Interface/Melsec/CMelsec.cs:373 |
| 470 | _emissionGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 455 | await | 비동기 완료를 기다립니다: await CheckStageReady(token).ConfigureAwait(false) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token).ConfigureAwait(false) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckStageReady(token) |
| 455 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connected(EN_EQP_MODULE.PowerMeter, target.PowerMeterNo) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CancellationTokenSource.CreateLinkedTokenSource(token) |
| 456 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: limit.CancelAfter(TimeoutMs) |
| 456 | using-declaration | 정리할 자원을 선언합니다: using var limit = CancellationTokenSource.CreateLinkedTokenSource(token); |
| 456 | variable-initializer | 변수의 초기값을 지정합니다: limit = CancellationTokenSource.CreateLinkedTokenSource(token) |
| 457 | await | 비동기 완료를 기다립니다: await WaitLaserReady(target.HeadNo, limit.Token).ConfigureAwait(false) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitLaserReady(target.HeadNo, limit.Token).ConfigureAwait(false) |
| 457 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: WaitLaserReady(target.HeadNo, limit.Token) |
| 458 | local-declaration | 지역 변수를 선언합니다: var r = _routes[target.HeadNo]; |
| 458 | variable-initializer | 변수의 초기값을 지정합니다: r = _routes[target.HeadNo] |
| 459 | await | 비동기 완료를 기다립니다: await _emissionGate.WaitAsync(limit.Token).ConfigureAwait(false) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emissionGate.WaitAsync(limit.Token).ConfigureAwait(false) |
| 459 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emissionGate.WaitAsync(limit.Token) |
| 460 | try | 예외 처리 범위입니다: try |
| 463 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureStageReady() |
| 465 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emitting.TryAdd(target.HeadNo, 0) |
| 466 | await | 비동기 완료를 기다립니다: await Automation.SetGalvoLaserOutput(r.X.AxisReference, true, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.SetGalvoLaserOutput(r.X.AxisReference, true, r.Task, r.X.AutomationNo, limit.Token).ConfigureAwait(false) |
| 466 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.SetGalvoLaserOutput(r.X.AxisReference, true, r.Task, r.X.AutomationNo, limit.Token) |
| 467 | assignment | 값을 대상에 대입합니다: _flagMayBeOn = true |
| 468 | await | 비동기 완료를 기다립니다: await Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 1, limit.Token), limit.Token).ConfigureAwait(false) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 1, limit.Token), limit.Token).ConfigureAwait(false) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 1, limit.Token), limit.Token) |
| 468 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 1, limit.Token) |
| 470 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emissionGate.Release() |
| 470 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["BeginMeasurement"]
 N0["L460 try"]
 M -->|포함| N0
 N1["L470 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EndMeasurement` · L472–490

[Drilling.Common/Interface/CPowerMeasureRun.cs:472–490](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L472-L490)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:447–447](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L447-L447) | EndMeasurement | False |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:505–505](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L505-L505) | EndMeasurement | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 474 | _routes.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CPowerMeasureDeviceSession.Route>.TryGetValue(int, out Drilling.Common.Interface.CPowerMeasureDeviceSession.Route) |
| 475 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource(System.TimeSpan) |
| 475 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 477 | _emitting.ContainsKey | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<int, byte>.ContainsKey(int) |
| 478 | Automation.SetGalvoLaserOutput(r.X.AxisReference, false, r.Task, r.X.AutomationNo, cleanup.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 478 | Automation.SetGalvoLaserOutput | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task<string> Drilling.Common.Automation.CAutomationManager.SetGalvoLaserOutput(string, bool, int, int, System.Threading.CancellationToken) · Drilling.Common/Automation/CAutomationManager.cs:552 |
| 479 | _emissionGate.WaitAsync(cleanup.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 479 | _emissionGate.WaitAsync | resolved | System.Threading.Tasks.Task System.Threading.SemaphoreSlim.WaitAsync(System.Threading.CancellationToken) |
| 482 | _emitting.TryRemove | resolved | bool System.Collections.Concurrent.ConcurrentDictionary<int, byte>.TryRemove(int, out byte) |
| 485 | Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 0, cleanup.Token), cleanup.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 485 | Task.Run | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Run(System.Action, System.Threading.CancellationToken) |
| 485 | Interfaces.Melsec.WriteWord | resolved | void Drilling.Common.Interface.CMelsec.WriteWord(string, double, System.Threading.CancellationToken) · Drilling.Common/Interface/Melsec/CMelsec.cs:373 |
| 489 | _emissionGate.Release | resolved | int System.Threading.SemaphoreSlim.Release() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 474 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _routes.TryGetValue(target.HeadNo, out var r) |
| 474 | if | 조건에 따라 분기합니다: if (!_routes.TryGetValue(target.HeadNo, out var r)) |
| 474 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource(TimeSpan.FromSeconds(5)) |
| 475 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 475 | using-declaration | 정리할 자원을 선언합니다: using var cleanup = new CancellationTokenSource(TimeSpan.FromSeconds(5)); |
| 475 | variable-initializer | 변수의 초기값을 지정합니다: cleanup = new CancellationTokenSource(TimeSpan.FromSeconds(5)) |
| 477 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emitting.ContainsKey(target.HeadNo) |
| 477 | if | 조건에 따라 분기합니다: if (_emitting.ContainsKey(target.HeadNo)) |
| 478 | await | 비동기 완료를 기다립니다: await Automation.SetGalvoLaserOutput(r.X.AxisReference, false, r.Task, r.X.AutomationNo, cleanup.Token).ConfigureAwait(false) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.SetGalvoLaserOutput(r.X.AxisReference, false, r.Task, r.X.AutomationNo, cleanup.Token).ConfigureAwait(false) |
| 478 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Automation.SetGalvoLaserOutput(r.X.AxisReference, false, r.Task, r.X.AutomationNo, cleanup.Token) |
| 479 | await | 비동기 완료를 기다립니다: await _emissionGate.WaitAsync(cleanup.Token).ConfigureAwait(false) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emissionGate.WaitAsync(cleanup.Token).ConfigureAwait(false) |
| 479 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emissionGate.WaitAsync(cleanup.Token) |
| 480 | try | 예외 처리 범위입니다: try |
| 482 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emitting.TryRemove(target.HeadNo, out _) |
| 483 | if | 조건에 따라 분기합니다: if (_emitting.Count == 0 && _flagMayBeOn) |
| 485 | await | 비동기 완료를 기다립니다: await Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 0, cleanup.Token), cleanup.Token).ConfigureAwait(false) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 0, cleanup.Token), cleanup.Token).ConfigureAwait(false) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 0, cleanup.Token), cleanup.Token) |
| 485 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.Melsec.WriteWord("PROCESS_SEQUENCE_TPM_LASER_ON", 0, cleanup.Token) |
| 486 | assignment | 값을 대상에 대입합니다: _flagMayBeOn = false |
| 489 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _emissionGate.Release() |
| 489 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EndMeasurement"]
 N0["L474 if"]
 M -->|포함| N0
 N1["L477 if"]
 M -->|포함| N1
 N2["L480 try"]
 M -->|포함| N2
 N3["L483 if"]
 N2 -->|포함| N3
 N4["L489 finally"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadPower` · L491–501

[Drilling.Common/Interface/CPowerMeasureRun.cs:491–501](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L491-L501)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<double> Drilling.Common.Interface.CPowerMeasureDeviceSession.ReadPower(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<double> |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 493 | EnsureStageReady | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.EnsureStageReady() · Drilling.Common/Interface/CPowerMeasureRun.cs:308 |
| 493 | Connected | resolved | void Drilling.Common.Interface.CPowerMeasureDeviceSession.Connected(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:270 |
| 494 | Interfaces.ExecutePowerMeterCommand(target.PowerMeterNo, EN_POWER_METER_COMMAND.ReadPower, 0, token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT>.ConfigureAwait(bool) |
| 494 | Interfaces.ExecutePowerMeterCommand | resolved | System.Threading.Tasks.Task<Drilling.Common.Interface.ST_DEVICE_COMMAND_RESULT> Drilling.Common.Interface.CInterfaceManager.ExecutePowerMeterCommand(int, Drilling.Common.Interface.EN_POWER_METER_COMMAND, double, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1530 |
| 495 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 496 | Sim | resolved | bool Drilling.Common.Interface.CPowerMeasureDeviceSession.Sim(Drilling.Common.Interface.EN_EQP_MODULE, int) · Drilling.Common/Interface/CPowerMeasureRun.cs:268 |
| 497 | CPowerMeter.TryReadPower | resolved | bool Drilling.Common.Interface.CPowerMeter.TryReadPower(string, out double) · Drilling.Common/Interface/Serial/CPowerMeter.cs:399 |
| 497 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 498 | Interfaces.GetPowerMeterStatus | resolved | Drilling.Common.Managers.ST_POWER_METER_STATUS Drilling.Common.Interface.CInterfaceManager.GetPowerMeterStatus(int, System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:1509 |
| 499 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 499 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureStageReady() |
| 493 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Connected(EN_EQP_MODULE.PowerMeter, target.PowerMeterNo) |
| 494 | await | 비동기 완료를 기다립니다: await Interfaces.ExecutePowerMeterCommand(target.PowerMeterNo, EN_POWER_METER_COMMAND.ReadPower, 0, token).ConfigureAwait(false) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.ExecutePowerMeterCommand(target.PowerMeterNo, EN_POWER_METER_COMMAND.ReadPower, 0, token).ConfigureAwait(false) |
| 494 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.ExecutePowerMeterCommand(target.PowerMeterNo, EN_POWER_METER_COMMAND.ReadPower, 0, token) |
| 494 | local-declaration | 지역 변수를 선언합니다: var result = await Interfaces.ExecutePowerMeterCommand(target.PowerMeterNo, EN_POWER_METER_COMMAND.ReadPower, 0, token).ConfigureAwait(false); |
| 494 | variable-initializer | 변수의 초기값을 지정합니다: result = await Interfaces.ExecutePowerMeterCommand(target.PowerMeterNo, EN_POWER_METER_COMMAND.ReadPower, 0, token).ConfigureAwait(false) |
| 495 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(result.Message) |
| 495 | if | 조건에 따라 분기합니다: if (!result.IsSuccess) |
| 495 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(result.Message); |
| 496 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Sim(EN_EQP_MODULE.PowerMeter, target.PowerMeterNo) |
| 496 | if | 조건에 따라 분기합니다: if (!Sim(EN_EQP_MODULE.PowerMeter, target.PowerMeterNo)) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeter.TryReadPower(result.Message, out var value) |
| 497 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("PowerMeter가 유효한 W 값을 응답하지 않았습니다.") |
| 497 | conditional-expression | 조건에 따라 결과식을 선택합니다: CPowerMeter.TryReadPower(result.Message, out var value) ? value : throw new InvalidOperationException("PowerMeter가 유효한 W 값을 응답하지 않았습니다.") |
| 497 | return | 호출자에게 값 또는 제어를 반환합니다: return CPowerMeter.TryReadPower(result.Message, out var value) ? value : throw new InvalidOperationException("PowerMeter가 유효한 W 값을 응답하지 않았습니다."); |
| 497 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("PowerMeter가 유효한 W 값을 응답하지 않았습니다.") |
| 498 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Interfaces.GetPowerMeterStatus(target.PowerMeterNo, token) |
| 498 | local-declaration | 지역 변수를 선언합니다: var status = Interfaces.GetPowerMeterStatus(target.PowerMeterNo, token); |
| 498 | variable-initializer | 변수의 초기값을 지정합니다: status = Interfaces.GetPowerMeterStatus(target.PowerMeterNo, token) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(status.MeasuredPower) |
| 499 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("PowerMeter 측정값 오류") |
| 499 | if | 조건에 따라 분기합니다: if (status.LastError != EN_POWER_METER_ERROR.Ok &#124;&#124; !double.IsFinite(status.MeasuredPower)) |
| 499 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("PowerMeter 측정값 오류"); |
| 500 | return | 호출자에게 값 또는 제어를 반환합니다: return status.MeasuredPower; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ReadPower"]
 N0["L495 if"]
 M -->|포함| N0
 N1["L496 if"]
 M -->|포함| N1
 N2["L499 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Finish` · L502–513

[Drilling.Common/Interface/CPowerMeasureRun.cs:502–513](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L502-L513)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.Finish(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| target | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 505 | EndMeasurement(target).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 505 | EndMeasurement | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CPowerMeasureDeviceSession.EndMeasurement(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET) · Drilling.Common/Interface/CPowerMeasureRun.cs:472 |
| 507 | _attenuators.TryGetValue | resolved | bool System.Collections.Generic.Dictionary<int, Drilling.Common.Interface.CAttenuatorPositioningService>.TryGetValue(int, out Drilling.Common.Interface.CAttenuatorPositioningService) |
| 509 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource(System.TimeSpan) |
| 509 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 509 | mover.StopPendingAsync(cleanup.Token).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 509 | mover.StopPendingAsync | resolved | System.Threading.Tasks.Task Drilling.Common.Interface.CAttenuatorPositioningService.StopPendingAsync(System.Threading.CancellationToken) · Drilling.Common/Interface/CInterfaceManager.cs:2405 |
| 510 | new AggregateException | resolved | System.AggregateException.AggregateException(params System.Exception[]) |
| 512 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?, System.Exception?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 504 | local-declaration | 지역 변수를 선언합니다: Exception? failure = null; |
| 504 | variable-initializer | 변수의 초기값을 지정합니다: failure = null |
| 505 | await | 비동기 완료를 기다립니다: await EndMeasurement(target).ConfigureAwait(false) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EndMeasurement(target).ConfigureAwait(false) |
| 505 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EndMeasurement(target) |
| 505 | try | 예외 처리 범위입니다: try |
| 506 | assignment | 값을 대상에 대입합니다: failure = error |
| 506 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 507 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _attenuators.TryGetValue(target.HeadNo, out var mover) |
| 507 | if | 조건에 따라 분기합니다: if (_attenuators.TryGetValue(target.HeadNo, out var mover) && mover.HasPendingStops) |
| 509 | await | 비동기 완료를 기다립니다: await mover.StopPendingAsync(cleanup.Token).ConfigureAwait(false) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource(TimeSpan.FromSeconds(5)) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(5) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mover.StopPendingAsync(cleanup.Token).ConfigureAwait(false) |
| 509 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mover.StopPendingAsync(cleanup.Token) |
| 509 | using-declaration | 정리할 자원을 선언합니다: using var cleanup = new CancellationTokenSource(TimeSpan.FromSeconds(5)); |
| 509 | variable-initializer | 변수의 초기값을 지정합니다: cleanup = new CancellationTokenSource(TimeSpan.FromSeconds(5)) |
| 509 | try | 예외 처리 범위입니다: try |
| 510 | assignment | 값을 대상에 대입합니다: failure = failure is null ? error : new AggregateException(failure, error) |
| 510 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new AggregateException(failure, error) |
| 510 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 510 | conditional-expression | 조건에 따라 결과식을 선택합니다: failure is null ? error : new AggregateException(failure, error) |
| 512 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException($"HEAD {target.HeadNo:00}: 종료 처리 실패 / {failure.Message}", failure) |
| 512 | if | 조건에 따라 분기합니다: if (failure is not null) |
| 512 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException($"HEAD {target.HeadNo:00}: 종료 처리 실패 / {failure.Message}", failure); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Finish"]
 N0["L505 try"]
 M -->|포함| N0
 N1["L506 catch"]
 N0 -->|포함| N1
 N2["L507 if"]
 M -->|포함| N2
 N3["L509 try"]
 N2 -->|포함| N3
 N4["L510 catch"]
 N3 -->|포함| N4
 N5["L512 if"]
 M -->|포함| N5
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `DisposeAsync` · L514–519

[Drilling.Common/Interface/CPowerMeasureRun.cs:514–519](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L514-L519)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.ValueTask Drilling.Common.Interface.CPowerMeasureDeviceSession.DisposeAsync() |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.ValueTask |
| 소속 타입 | source:Drilling.Common/Interface/CPowerMeasureRun.cs:14138:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Interface/CPowerMeasureRun.cs:172–172](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.Common/Interface/CPowerMeasureRun.cs#L172-L172) | _session.DisposeAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 517 | Task.WhenAll(targets.Select(Finish)).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable System.Threading.Tasks.Task.ConfigureAwait(bool) |
| 517 | Task.WhenAll | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.WhenAll(System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task>) |
| 517 | targets.Select | resolved | System.Collections.Generic.IEnumerable<System.Threading.Tasks.Task> System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET>.Select<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task>(System.Func<Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, System.Threading.Tasks.Task>) |
| 518 | .Dispose | resolved | void Drilling.Common.Station.CStageReviewSequences.Session.Dispose() · Drilling.Common/Station/CStageReviewSequences.cs:502 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 517 | await | 비동기 완료를 기다립니다: await Task.WhenAll(targets.Select(Finish)).ConfigureAwait(false) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(Finish)).ConfigureAwait(false) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.WhenAll(targets.Select(Finish)) |
| 517 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(Finish) |
| 518 | assignment | 값을 대상에 대입합니다: _stage = null |
| 518 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Dispose() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Interface/CPowerMeasureRun.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
