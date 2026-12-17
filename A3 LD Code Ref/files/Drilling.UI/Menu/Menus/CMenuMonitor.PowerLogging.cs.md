# Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | ef6003f74a82be9b665afb275fdf777d40b7e9eec1bdfbc172d983e9d4b8f0de |
| 파일 분류 | code |
| 원본 크기/행 | 7,357 bytes / 115 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/5f63f3b90a0871336a22.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuMonitor | ClassDeclaration | 5–115 | CMenuMonitor |
| PowerTuneLog | ClassDeclaration | 8–114 | PowerTuneLog |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _runId | FieldDeclaration | L10–10 | string Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._runId |
| _started | FieldDeclaration | L11–11 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._started |
| _clock | FieldDeclaration | L12–12 | long Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._clock |
| _trace | FieldDeclaration | L13–13 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._trace |
| _samples | FieldDeclaration | L14–14 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._samples |
| _lastActual | FieldDeclaration | L15–15 | double? Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._lastActual |
| _target | FieldDeclaration | L16–18 | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._target |
| Add | MethodDeclaration | L20–30 | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Add(string, int, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?) |
| Decision | MethodDeclaration | L32–69 | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Decision(int, Drilling.UI.Menu.Menus.CMenuMonitor.ST_POWER_METER_TUNE_SETTINGS, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>, double) |
| Reference | LocalFunctionStatement | L40–40 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) |
| Measured | MethodDeclaration | L71–86 | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Measured(int, double, Drilling.UI.Menu.Menus.CMenuMonitor.ST_POWER_METER_READ_RESULT, string, Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT) |
| TrySaveAsync | MethodDeclaration | L88–100 | System.Threading.Tasks.Task<string?> Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.TrySaveAsync(string, string, string) |
| Report | MethodDeclaration | L102–113 | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Report(string, string) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_runId` · L10–10

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:10–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L10-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._runId |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 10 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 10 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 10 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 10 | variable-initializer | 변수의 초기값을 지정합니다: _runId = Guid.NewGuid().ToString("N") |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_started` · L11–11

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:11–11](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L11-L11)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.DateTimeOffset Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._started |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.DateTimeOffset |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 11 | variable-initializer | 변수의 초기값을 지정합니다: _started = DateTimeOffset.UtcNow |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_clock` · L12–12

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._clock |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | long |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 12 | System.Diagnostics.Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Stopwatch.GetTimestamp() |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: _clock = System.Diagnostics.Stopwatch.GetTimestamp() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_trace` · L13–13

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._trace |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: _trace = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_samples` · L14–14

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._samples |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 14 | variable-initializer | 변수의 초기값을 지정합니다: _samples = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_lastActual` · L15–15

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | double? Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._lastActual |
| 접근/수식자 | Private / private |
| 반환/값 타입 | double? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_target` · L16–18

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:16–18](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L16-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog._target |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TARGET.ST_POWER_MEASURE_TARGET(int, int, double, Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS) · Drilling.Common/Interface/CPowerMeasureService.cs:338 |
| 17 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_OPTIONS.ST_POWER_MEASURE_OPTIONS(string, int, int, int) · Drilling.Common/Interface/CPowerMeasureService.cs:339 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(head, sensor, settings.TargetPower, new(settings.Mode, settings.SettleTimeMs, settings.MeasureCount, settings.MeasureIntervalMs) { ToleranceW = settings.ToleranceW, MaximumAttempts = settings.MaxIterations, CoolingTi… |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: _target = new(head, sensor, settings.TargetPower, new(settings.Mode, settings.SettleTimeMs, settings.MeasureCount, settings.MeasureIntervalMs) { ToleranceW = settings.ToleranceW, MaximumAttempts = settings.MaxIterations, CoolingTi |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(settings.Mode, settings.SettleTimeMs, settings.MeasureCount, settings.MeasureIntervalMs) { ToleranceW = settings.ToleranceW, MaximumAttempts = settings.MaxIterations, CoolingTimeMs = 0 } |
| 18 | assignment | 값을 대상에 대입합니다: ToleranceW = settings.ToleranceW |
| 18 | assignment | 값을 대상에 대입합니다: MaximumAttempts = settings.MaxIterations |
| 18 | assignment | 값을 대상에 대입합니다: CoolingTimeMs = 0 |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Add` · L20–30

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:20–30](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L20-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Add(string, int, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | string | None | False /  |
| attempt | int | None | False /  |
| detail | string | None | False /  |
| requested | double? | None | True / null |
| actual | double? | None | True / null |
| measured | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? | None | True / null |
| decision | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L37-L37) | Add | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L68-L68) | Add | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:83–85](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L83-L85) | Add | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:105–106](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L105-L106) | Add | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5957–5957](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5957-L5957) | powerLog.Add | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5970–5970](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5970-L5970) | powerLog.Add | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5980–5980](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5980-L5980) | powerLog.Add | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | _trace.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.Add(Drilling.Common.Interface.ST_POWER_MEASURE_TRACE) |
| 23 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_TRACE.ST_POWER_MEASURE_TRACE(string, long, System.DateTimeOffset, double, string, int, int, int, string, double, double, string) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:23 |
| 24 | System.Diagnostics.Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _trace.Add(new(_runId, _trace.Count + 1L, DateTimeOffset.UtcNow, System.Diagnostics.Stopwatch.GetElapsedTime(_clock).TotalMilliseconds, "MANUAL", head, sensor, attempt, state, settings.TargetPower, settings.ToleranceW, d… |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_runId, _trace.Count + 1L, DateTimeOffset.UtcNow, System.Diagnostics.Stopwatch.GetElapsedTime(_clock).TotalMilliseconds, "MANUAL", head, sensor, attempt, state, settings.TargetPower, settings.ToleranceW, detail) { Re… |
| 24 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Stopwatch.GetElapsedTime(_clock) |
| 27 | assignment | 값을 대상에 대입합니다: RequestedAngle = requested |
| 27 | assignment | 값을 대상에 대입합니다: ActualAngle = actual |
| 27 | assignment | 값을 대상에 대입합니다: Measurement = measured |
| 27 | assignment | 값을 대상에 대입합니다: Decision = decision |
| 28 | assignment | 값을 대상에 대입합니다: ReferenceAngleBasis = "REQUESTED_SETPOINT" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Decision` · L32–69

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:32–69](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L32-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Decision(int, Drilling.UI.Menu.Menus.CMenuMonitor.ST_POWER_METER_TUNE_SETTINGS, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>, double) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| attempt | int | None | False /  |
| currentSettings | Drilling.UI.Menu.Menus.CMenuMonitor.ST_POWER_METER_TUNE_SETTINGS | None | False /  |
| samples | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE> | None | False /  |
| chosen | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5967–5967](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5967-L5967) | powerLog.Decision | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | Add | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Add(string, int, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:20 |
| 43 | TryFindPowerMeterTuneBracket | resolved | bool Drilling.UI.Menu.Menus.CMenuMonitor.TryFindPowerMeterTuneBracket(System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>, out Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE?, out Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE?) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:6232 |
| 45 | Reference | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:40 |
| 45 | Reference | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:40 |
| 46 | CalculatePowerMeterBracketCandidate | resolved | double Drilling.UI.Menu.Menus.CMenuMonitor.CalculatePowerMeterBracketCandidate(Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE, Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:6263 |
| 47 | new | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.ST_POWER_CORRECTION_DECISION(string, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?, double?, double, double, double, double?, string) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:10 |
| 47 | CPowerMeasureEvidence.Slope | resolved | double? Drilling.Common.Interface.CPowerMeasureEvidence.Slope(Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:47 |
| 54 | FindBestPowerMeterTuneSample | resolved | Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE Drilling.UI.Menu.Menus.CMenuMonitor.FindBestPowerMeterTuneSample(System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:6288 |
| 55 | samples.Where(sample => sample.Attempt != best.Attempt && Math.Abs(sample.AttPosition - best.AttPosition) >= .0001) .OrderBy(sample => Math.Abs(sample.AttPosition - best.AttPosition)).FirstOrDefault | resolved | Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>.FirstOrDefault<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>() |
| 55 | samples.Where(sample => sample.Attempt != best.Attempt && Math.Abs(sample.AttPosition - best.AttPosition) >= .0001) .OrderBy | resolved | System.Linq.IOrderedEnumerable<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>.OrderBy<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE, double>(System.Func<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE, double>) |
| 55 | samples.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE> System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>.Where<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>(System.Func<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE, bool>) |
| 55 | Math.Abs | resolved | double System.Math.Abs(double) |
| 56 | Math.Abs | resolved | double System.Math.Abs(double) |
| 57 | Reference | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:40 |
| 57 | Reference | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:40 |
| 58 | SelectPowerMeterTuneDirection | resolved | int Drilling.UI.Menu.Menus.CMenuMonitor.SelectPowerMeterTuneDirection(Drilling.UI.Menu.Menus.CMenuMonitor.ST_POWER_METER_TUNE_SETTINGS, System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE>, Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) · Drilling.UI/Menu/Menus/CMenuMonitor.cs:6307 |
| 60 | CPowerMeasureEvidence.Slope | resolved | double? Drilling.Common.Interface.CPowerMeasureEvidence.Slope(Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:47 |
| 62 | Math.Abs | resolved | double System.Math.Abs(double) |
| 62 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 62 | Math.Abs | resolved | double System.Math.Abs(double) |
| 63 | new | resolved | Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION.ST_POWER_CORRECTION_DECISION(string, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE, Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE?, double?, double, double, double, double?, string) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:10 |
| 65 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 68 | Add | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Add(string, int, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 35 | if | 조건에 따라 분기합니다: if (samples.Count == 0) |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("INITIAL_POSITION", attempt, "Existing Monitor initial requested position; no slope yet.", chosen) |
| 38 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 41 | local-declaration | 지역 변수를 선언합니다: var current = samples[^1].AttPosition; |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: current = samples[^1].AttPosition |
| 42 | local-declaration | 지역 변수를 선언합니다: ST_POWER_CORRECTION_DECISION decision; |
| 43 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TryFindPowerMeterTuneBracket(samples, out var a, out var b) |
| 43 | if | 조건에 따라 분기합니다: if (TryFindPowerMeterTuneBracket(samples, out var a, out var b) && a is not null && b is not null) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reference(a) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reference(b) |
| 45 | local-declaration | 지역 변수를 선언합니다: var first = Reference(a); |
| 45 | local-declaration | 지역 변수를 선언합니다: var second = Reference(b); |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: first = Reference(a) |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: second = Reference(b) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CalculatePowerMeterBracketCandidate(a, b) |
| 46 | local-declaration | 지역 변수를 선언합니다: var raw = CalculatePowerMeterBracketCandidate(a, b); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: raw = CalculatePowerMeterBracketCandidate(a, b) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureEvidence.Slope(first, second) |
| 47 | assignment | 값을 대상에 대입합니다: decision = new("MONITOR_GUARDED_BRACKET", first, second, CPowerMeasureEvidence.Slope(first, second), raw, chosen, current, null, "Reference angles are commanded setpoints. RawNext is after the existing bracket guard; Next includes |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("MONITOR_GUARDED_BRACKET", first, second, CPowerMeasureEvidence.Slope(first, second), raw, chosen, current, null, "Reference angles are commanded setpoints. RawNext is after the existing bracket guard; Next includes … |
| 50 | assignment | 값을 대상에 대입합니다: SlopeRoleOverride = "REQUESTED_ANGLE_ESTIMATE" |
| 52 | else | 앞 조건이 거짓인 경로입니다: else |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FindBestPowerMeterTuneSample(samples) |
| 54 | local-declaration | 지역 변수를 선언합니다: var best = FindBestPowerMeterTuneSample(samples); |
| 54 | variable-initializer | 변수의 초기값을 지정합니다: best = FindBestPowerMeterTuneSample(samples) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(sample => sample.Attempt != best.Attempt && Math.Abs(sample.AttPosition - best.AttPosition) >= .0001) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(sample.AttPosition - best.AttPosition) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(sample => sample.Attempt != best.Attempt && Math.Abs(sample.AttPosition - best.AttPosition) >= .0001) .OrderBy(sample => Math.Abs(sample.AttPosition - best.AttPosition)).FirstOrDefault() |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: samples.Where(sample => sample.Attempt != best.Attempt && Math.Abs(sample.AttPosition - best.AttPosition) >= .0001) .OrderBy(sample => Math.Abs(sample.AttPosition - best.AttPosition)) |
| 55 | local-declaration | 지역 변수를 선언합니다: var nearest = samples.Where(sample => sample.Attempt != best.Attempt && Math.Abs(sample.AttPosition - best.AttPosition) >= .0001) .OrderBy(sample => Math.Abs(sample.AttPosition - best.AttPosition)).FirstOrDefault(); |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: nearest = samples.Where(sample => sample.Attempt != best.Attempt && Math.Abs(sample.AttPosition - best.AttPosition) >= .0001) .OrderBy(sample => Math.Abs(sample.AttPosition - best.AttPosition)).FirstOrDefault() |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(sample.AttPosition - best.AttPosition) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reference(best) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Reference(nearest) |
| 57 | conditional-expression | 조건에 따라 결과식을 선택합니다: nearest is null ? null : Reference(nearest) |
| 57 | local-declaration | 지역 변수를 선언합니다: var first = Reference(best); |
| 57 | local-declaration | 지역 변수를 선언합니다: var second = nearest is null ? null : Reference(nearest); |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: first = Reference(best) |
| 57 | variable-initializer | 변수의 초기값을 지정합니다: second = nearest is null ? null : Reference(nearest) |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectPowerMeterTuneDirection(currentSettings, samples, best) |
| 58 | local-declaration | 지역 변수를 선언합니다: var direction = SelectPowerMeterTuneDirection(currentSettings, samples, best); |
| 58 | variable-initializer | 변수의 초기값을 지정합니다: direction = SelectPowerMeterTuneDirection(currentSettings, samples, best) |
| 59 | conditional-expression | 조건에 따라 결과식을 선택합니다: direction > 0 ? currentSettings.AttMaximum : currentSettings.AttMinimum |
| 59 | local-declaration | 지역 변수를 선언합니다: var boundary = direction > 0 ? currentSettings.AttMaximum : currentSettings.AttMinimum; |
| 59 | variable-initializer | 변수의 초기값을 지정합니다: boundary = direction > 0 ? currentSettings.AttMaximum : currentSettings.AttMinimum |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CPowerMeasureEvidence.Slope(first, second) |
| 60 | local-declaration | 지역 변수를 선언합니다: var slope = CPowerMeasureEvidence.Slope(first, second); |
| 60 | variable-initializer | 변수의 초기값을 지정합니다: slope = CPowerMeasureEvidence.Slope(first, second) |
| 61 | conditional-expression | 조건에 따라 결과식을 선택합니다: slope.HasValue ? -best.Error / slope.Value : double.NaN |
| 61 | local-declaration | 지역 변수를 선언합니다: var predicted = slope.HasValue ? -best.Error / slope.Value : double.NaN; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: predicted = slope.HasValue ? -best.Error / slope.Value : double.NaN |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(slope.Value) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(predicted) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(predicted) |
| 62 | local-declaration | 지역 변수를 선언합니다: var usesSlope = slope.HasValue && Math.Abs(slope.Value) >= .000000001 && double.IsFinite(predicted) && Math.Abs(predicted) >= .0001; |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: usesSlope = slope.HasValue && Math.Abs(slope.Value) >= .000000001 && double.IsFinite(predicted) && Math.Abs(predicted) >= .0001 |
| 63 | assignment | 값을 대상에 대입합니다: decision = new("MONITOR_BOUNDARY_BISECTION", first, second, slope, (best.AttPosition + boundary) / 2, chosen, current, null, FormattableString.Invariant($"Requested-angle references; Direction={direction}; Boundary_deg={boundary:R |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("MONITOR_BOUNDARY_BISECTION", first, second, slope, (best.AttPosition + boundary) / 2, chosen, current, null, FormattableString.Invariant($"Requested-angle references; Direction={direction}; Boundary_deg={boundary:R}… |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"Requested-angle references; Direction={direction}; Boundary_deg={boundary:R}; midpoint then rounding/visited-position fallback.") |
| 66 | assignment | 값을 대상에 대입합니다: SlopeRoleOverride = usesSlope ? "REQUESTED_ANGLE_DIRECTION" : "OBSERVATION_ONLY" |
| 66 | conditional-expression | 조건에 따라 결과식을 선택합니다: usesSlope ? "REQUESTED_ANGLE_DIRECTION" : "OBSERVATION_ONLY" |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("CORRECTION_DECISION", attempt, decision.Detail, chosen, decision: decision) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Decision"]
 N0["L35 if"]
 M -->|포함| N0
 N1["L43 if"]
 M -->|포함| N1
 N2["L52 else"]
 N1 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Reference` · L40–40

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L40-L40)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE Reference(Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| sample | Drilling.UI.Menu.Menus.ST_POWER_METER_TUNE_SAMPLE | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L45-L45) | Reference | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:45–45](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L45-L45) | Reference | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L57-L57) | Reference | False |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L57-L57) | Reference | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 40 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REFERENCE.ST_POWER_MEASURE_REFERENCE(int?, double, double) · Drilling.Common/Interface/CPowerMeasureEvidence.cs:7 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(sample.Attempt, sample.AttPosition, sample.Power) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Measured` · L71–86

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:71–86](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L71-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Measured(int, double, Drilling.UI.Menu.Menus.CMenuMonitor.ST_POWER_METER_READ_RESULT, string, Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| attempt | int | None | False /  |
| requested | double | None | False /  |
| result | Drilling.UI.Menu.Menus.CMenuMonitor.ST_POWER_METER_READ_RESULT | None | False /  |
| state | string | None | False /  |
| position | Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:5994–5994](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L5994-L5994) | powerLog.Measured | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 75 | position.IsFresh | resolved | bool Drilling.Common.Interface.ST_ATTENUATOR_STATUS_SNAPSHOT.IsFresh(System.TimeSpan) · Drilling.Common/Interface/CInterfaceManager.cs:2572 |
| 75 | TimeSpan.FromSeconds | resolved | System.TimeSpan System.TimeSpan.FromSeconds(long) |
| 77 | new ST_POWER_MEASURE_SAMPLE | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE.ST_POWER_MEASURE_SAMPLE(int, double, double, double, string) · Drilling.Common/Interface/CPowerMeasureService.cs:358 |
| 82 | _samples.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.Add(Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE) |
| 83 | Add | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Add(string, int, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:20 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: position.IsFresh(TimeSpan.FromSeconds(2)) |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromSeconds(2) |
| 75 | local-declaration | 지역 변수를 선언합니다: var fresh = position.IsFresh(TimeSpan.FromSeconds(2)); |
| 75 | variable-initializer | 변수의 초기값을 지정합니다: fresh = position.IsFresh(TimeSpan.FromSeconds(2)) |
| 76 | assignment | 값을 대상에 대입합니다: _lastActual = position.IsValid && fresh && position.IsInPosition ? position.Value!.CurrentPosition : null |
| 76 | conditional-expression | 조건에 따라 결과식을 선택합니다: position.IsValid && fresh && position.IsInPosition ? position.Value!.CurrentPosition : null |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_POWER_MEASURE_SAMPLE(attempt, requested, result.Power, result.Power - settings.TargetPower, state) { RequestedAngle = requested, MoveRequested = true, Readings = result.Readings, MeasuredAtUtc = result.LastReadCom… |
| 77 | local-declaration | 지역 변수를 선언합니다: var sample = new ST_POWER_MEASURE_SAMPLE(attempt, requested, result.Power, result.Power - settings.TargetPower, state) { RequestedAngle = requested, MoveRequested = true, Readings = result.Readings, MeasuredAtUtc = result.LastRead |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: sample = new ST_POWER_MEASURE_SAMPLE(attempt, requested, result.Power, result.Power - settings.TargetPower, state) { RequestedAngle = requested, MoveRequested = true, Readings = result.Readings, MeasuredAtUtc = result.LastReadComp |
| 79 | assignment | 값을 대상에 대입합니다: RequestedAngle = requested |
| 79 | assignment | 값을 대상에 대입합니다: MoveRequested = true |
| 79 | assignment | 값을 대상에 대입합니다: Readings = result.Readings |
| 80 | assignment | 값을 대상에 대입합니다: MeasuredAtUtc = result.LastReadCompletedUtc |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _samples.Add(sample) |
| 83 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("MEASURED", attempt, $"ReferenceAngle=REQUESTED_SETPOINT; Actual is cached pre-read observation only; ATTState={position.State}; Valid={position.IsValid}; Fresh={fresh}; InPosition={position.IsInPosition}; Version={p… |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `TrySaveAsync` · L88–100

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:88–100](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L88-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.TrySaveAsync(string, string, string) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| configRoot | string | None | False /  |
| state | string | None | False /  |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.cs:6029–6029](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.cs#L6029-L6029) | powerLog.TrySaveAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | Task.Run(() => Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(configRoot, Report(state, message))).ConfigureAwait | resolved | System.Runtime.CompilerServices.ConfiguredTaskAwaitable<string> System.Threading.Tasks.Task<string>.ConfigureAwait(bool) |
| 92 | Task.Run | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.Run<string>(System.Func<string>) |
| 92 | Drilling.File.PowerTable.CPowerUnifiedLogFile.Append | resolved | string Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(string, Drilling.Common.Interface.ST_POWER_MEASURE_REPORT, System.TimeSpan?) · Drilling.File/PowerTable/CPowerUnifiedLogFile.cs:38 |
| 92 | Report | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Report(string, string) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:102 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 90 | try | 예외 처리 범위입니다: try |
| 92 | await | 비동기 완료를 기다립니다: await Task.Run(() => Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(configRoot, Report(state, message))).ConfigureAwait(false) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(configRoot, Report(state, message))).ConfigureAwait(false) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(configRoot, Report(state, message))) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Drilling.File.PowerTable.CPowerUnifiedLogFile.Append(configRoot, Report(state, message)) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Report(state, message) |
| 93 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 95 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 98 | return | 호출자에게 값 또는 제어를 반환합니다: return "MONITOR 통합 로그 · " + error.Message; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["TrySaveAsync"]
 N0["L90 try"]
 M -->|포함| N0
 N1["L95 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Report` · L102–113

[Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:102–113](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L102-L113)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Report(string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:246:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| state | string | None | False /  |
| message | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs#L92-L92) | Report | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 105 | Add | resolved | void Drilling.UI.Menu.Menus.CMenuMonitor.PowerTuneLog.Add(string, int, string, double?, double?, Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE?, Drilling.Common.Interface.ST_POWER_CORRECTION_DECISION?) · Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs:20 |
| 105 | _samples.LastOrDefault | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.LastOrDefault<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>() |
| 107 | new ST_POWER_MEASURE_HEAD | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_HEAD.ST_POWER_MEASURE_HEAD(Drilling.Common.Interface.ST_POWER_MEASURE_TARGET, string, double?, double?, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>) · Drilling.Common/Interface/CPowerMeasureService.cs:365 |
| 107 | _samples.LastOrDefault | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE? System.Collections.Generic.IEnumerable<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.LastOrDefault<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>() |
| 108 | _samples.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE> System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_SAMPLE>.AsReadOnly() |
| 108 | _trace.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE> System.Collections.Generic.List<Drilling.Common.Interface.ST_POWER_MEASURE_TRACE>.AsReadOnly() |
| 109 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_REPORT.ST_POWER_MEASURE_REPORT(string, string, System.DateTimeOffset, System.DateTimeOffset, Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT, System.Collections.Generic.IReadOnlyDictionary<int, bool>) · Drilling.Common/Interface/CPowerMeasureReport.cs:7 |
| 110 | new | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT.ST_POWER_MEASURE_SNAPSHOT(bool, System.Collections.Generic.IReadOnlyList<Drilling.Common.Interface.ST_POWER_MEASURE_HEAD>, string) · Drilling.Common/Interface/CPowerMeasureService.cs:373 |
| 111 | new Dictionary<int, bool> | resolved | System.Collections.Generic.Dictionary<int, bool>.Dictionary() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 104 | conditional-expression | 조건에 따라 결과식을 선택합니다: state == "WARN" ? "NG" : state |
| 104 | local-declaration | 지역 변수를 선언합니다: var headState = state == "WARN" ? "NG" : state; |
| 104 | variable-initializer | 변수의 초기값을 지정합니다: headState = state == "WARN" ? "NG" : state |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _samples.LastOrDefault() |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Add("HEAD_" + headState, _samples.LastOrDefault()?.Attempt ?? 0, message + "; Table/Recipe save NOT_APPLICABLE.") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _samples.LastOrDefault() |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_POWER_MEASURE_HEAD(_target, headState, _lastActual, _samples.LastOrDefault()?.Power, message, _samples.AsReadOnly()) { Trace = _trace.AsReadOnly(), TableState = "NOT_APPLICABLE" } |
| 107 | local-declaration | 지역 변수를 선언합니다: var result = new ST_POWER_MEASURE_HEAD(_target, headState, _lastActual, _samples.LastOrDefault()?.Power, message, _samples.AsReadOnly()) { Trace = _trace.AsReadOnly(), TableState = "NOT_APPLICABLE" }; |
| 107 | variable-initializer | 변수의 초기값을 지정합니다: result = new ST_POWER_MEASURE_HEAD(_target, headState, _lastActual, _samples.LastOrDefault()?.Power, message, _samples.AsReadOnly()) { Trace = _trace.AsReadOnly(), TableState = "NOT_APPLICABLE" } |
| 108 | assignment | 값을 대상에 대입합니다: Trace = _trace.AsReadOnly() |
| 108 | assignment | 값을 대상에 대입합니다: TableState = "NOT_APPLICABLE" |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _samples.AsReadOnly() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _trace.AsReadOnly() |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(recipe, "MANUAL", _started, DateTimeOffset.UtcNow, new(false, new[] { result }, "MONITOR_TUNE") { RunId = _runId, Origin = "MANUAL" }, new Dictionary<int, bool> { [head] = simulation }) { Source = "MONITOR_POWER_TUNE… |
| 109 | return | 호출자에게 값 또는 제어를 반환합니다: return new(recipe, "MANUAL", _started, DateTimeOffset.UtcNow, new(false, new[] { result }, "MONITOR_TUNE") { RunId = _runId, Origin = "MANUAL" }, new Dictionary<int, bool> { [head] = simulation }) { Source = "MONITOR_POWER_TUNE",  |
| 110 | assignment | 값을 대상에 대입합니다: RunId = _runId |
| 110 | assignment | 값을 대상에 대입합니다: Origin = "MANUAL" |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(false, new[] { result }, "MONITOR_TUNE") { RunId = _runId, Origin = "MANUAL" } |
| 111 | assignment | 값을 대상에 대입합니다: [head] = simulation |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<int, bool> { [head] = simulation } |
| 112 | assignment | 값을 대상에 대입합니다: Source = "MONITOR_POWER_TUNE" |
| 112 | assignment | 값을 대상에 대입합니다: ExecutionMode = "MANUAL" |
| 112 | assignment | 값을 대상에 대입합니다: Trigger = "MONITOR_START" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuMonitor.PowerLogging.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
