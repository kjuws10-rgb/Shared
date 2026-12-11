# Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 2ded8102126e083b3493ba33ef71b9a91d0e34874e05ac8de11dd1d65d610e78 |
| 파일 분류 | code |
| 원본 크기/행 | 10,061 bytes / 149 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/a4e706e6f2f8e574cb73.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualInspectionReplayBackend | ClassDeclaration | 10–149 | CManualInspectionReplayBackend: IManualInspectionBackend |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _scenario | FieldDeclaration | L12–12 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._scenario |
| _imported | FieldDeclaration | L13–13 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._imported |
| _source | FieldDeclaration | L14–14 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._source |
| _values | FieldDeclaration | L15–15 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._values |
| _truth | FieldDeclaration | L16–16 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._truth |
| _request | FieldDeclaration | L17–17 | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._request |
| _stop | FieldDeclaration | L18–18 | bool Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._stop |
| _attempt | FieldDeclaration | L19–19 | int Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._attempt |
| _faultAt | FieldDeclaration | L20–20 | int Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._faultAt |
| _positionKey | FieldDeclaration | L21–21 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._positionKey |
| IsSimulation | PropertyDeclaration | L22–22 | bool Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.IsSimulation |
| StateDirectory | PropertyDeclaration | L23–23 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.StateDirectory |
| get_StateDirectory | GetAccessorDeclaration | L23–23 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.StateDirectory.get |
| LastSavedValues | PropertyDeclaration | L24–24 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.LastSavedValues |
| .ctor | ConstructorDeclaration | L25–29 | Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.CManualInspectionReplayBackend(string, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) |
| Configure | MethodDeclaration | L30–36 | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Configure(Drilling.UI.Views.CManualInspectionUiRequest) |
| LoadAsync | MethodDeclaration | L37–79 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| Field | LocalFunctionStatement | L70–76 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) |
| GuardOperation | MethodDeclaration | L80–80 | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.GuardOperation() |
| EnsureCurrentAsync | MethodDeclaration | L81–82 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ReadCurrentPositionAsync | MethodDeclaration | L83–88 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| ExecutePointAsync | MethodDeclaration | L89–107 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L108–110 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L111–114 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| ExecuteFlyingAsync | MethodDeclaration | L115–132 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| SaveAsync | MethodDeclaration | L133–141 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| Stop | MethodDeclaration | L142–142 | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Stop() |
| Measure | MethodDeclaration | L143–148 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Measure(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_scenario` · L12–12

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._scenario |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_imported` · L13–13

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._imported |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_source` · L14–14

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionSource? Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._source |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_values` · L15–15

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._values |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | variable-initializer | 변수의 초기값을 지정합니다: _values = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_truth` · L16–16

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._truth |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: _truth = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_request` · L17–17

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiRequest Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._request |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiRequest |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 17 | new | resolved | Drilling.UI.Views.CManualInspectionUiRequest.CManualInspectionUiRequest() · Drilling.UI/Views/CManualInspectionUiContract.cs:290 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 17 | variable-initializer | 변수의 초기값을 지정합니다: _request = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stop` · L18–18

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._stop |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_attempt` · L19–19

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._attempt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_faultAt` · L20–20

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._faultAt |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_positionKey` · L21–21

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend._positionKey |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: _positionKey = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L22–22

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StateDirectory` · L23–23

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.StateDirectory |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StateDirectory` · L23–23

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.StateDirectory.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `LastSavedValues` · L24–24

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.LastSavedValues |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L25–29

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:25–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L25-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.CManualInspectionReplayBackend(string, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| scenario | string | None | False /  |
| directory | string | None | False /  |
| imported | Drilling.Common.Review.ManualInspection.ST_MANUAL_SESSION? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L107-L107) | new CManualInspectionReplayBackend | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L119-L119) | new CManualInspectionReplayBackend | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 27 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 28 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("지원하지 않는 SIM 예제입니다.") |
| 27 | if | 조건에 따라 분기합니다: if (scenario is not ("normal" or "good" or "stress")) |
| 27 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("지원하지 않는 SIM 예제입니다."); |
| 28 | assignment | 값을 대상에 대입합니다: _scenario = scenario |
| 28 | assignment | 값을 대상에 대입합니다: _imported = imported |
| 28 | assignment | 값을 대상에 대입합니다: StateDirectory = Path.Combine(directory, "Simulation") |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(directory, "Simulation") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L27 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Configure` · L30–36

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:30–36](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L30-L36)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Configure(Drilling.UI.Views.CManualInspectionUiRequest) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionController.cs:1035–1035](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionController.cs#L1035-L1035) | replay.Configure | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:109–109](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L109-L109) | replay.Configure | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:121–121](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L121-L121) | replay.Configure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 32 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 34 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 35 | Math.Max | resolved | int System.Math.Max(int, int) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(request.Speed) |
| 32 | if | 조건에 따라 분기합니다: if (!double.IsFinite(request.Speed) &#124;&#124; request.Speed <= 0 &#124;&#124; request.Speed > 16 &#124;&#124; request.Fault is not ("NONE" or "VISION_TIMEOUT" or "PLC_STALE" or "UID_MISMATCH")) |
| 34 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SIM 속도/오류 조건을 확인하세요.") |
| 34 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SIM 속도/오류 조건을 확인하세요."); |
| 35 | assignment | 값을 대상에 대입합니다: _request = request |
| 35 | assignment | 값을 대상에 대입합니다: _attempt = 0 |
| 35 | assignment | 값을 대상에 대입합니다: _faultAt = Math.Max(0, request.Keys.Count / 2) |
| 35 | assignment | 값을 대상에 대입합니다: _stop = false |
| 35 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(0, request.Keys.Count / 2) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Configure"]
 N0["L32 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadAsync` · L37–79

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:37–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L37-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.LoadAsync(string?, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyList<string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| resultPath | string? | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| displayKeys | System.Collections.Generic.IReadOnlyList<string>? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:108–108](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L108-L108) | replay.LoadAsync | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:120–120](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L120-L120) | replay.LoadAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 39 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 41 | new ST_MANUAL_CONTEXT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT.ST_MANUAL_CONTEXT(string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:13 |
| 41 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 41 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 42 | new List<ST_MANUAL_POINT> | resolved | System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.List(int) |
| 42 | _truth.Clear | resolved | void System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Clear() |
| 45 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 48 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 48 | Math.Sin | resolved | double System.Math.Sin(double) |
| 49 | Math.Cos | resolved | double System.Math.Cos(double) |
| 51 | new ST_MANUAL_POINT | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT.ST_MANUAL_POINT(string, int, int, int, int, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:77 |
| 57 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 62 | Measure | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Measure(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:143 |
| 66 | points.Add | resolved | void System.Collections.Generic.List<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.Add(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT) |
| 68 | points.ToDictionary | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.ToDictionary<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, string>, System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 68 | .ActiveValuesByPointKey.GetValueOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.GetValueOrDefault<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>(string) |
| 69 | new ST_MANUAL_LIMITS | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS.ST_MANUAL_LIMITS(double, double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:20 |
| 77 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 78 | Task.FromResult | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionSource> System.Threading.Tasks.Task.FromResult<Drilling.UI.Menu.Menus.CManualInspectionSource>(Drilling.UI.Menu.Menus.CManualInspectionSource) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SIM 예제는 실제 결과 파일과 섞지 않습니다.") |
| 39 | if | 조건에 따라 분기합니다: if (resultPath is not null) |
| 39 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SIM 예제는 실제 결과 파일과 섞지 않습니다."); |
| 40 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scenario == "stress" ? 25 : 8 |
| 40 | conditional-expression | 조건에 따라 결과식을 선택합니다: n == 25 ? .16 : .5 |
| 40 | local-declaration | 지역 변수를 선언합니다: var n = _scenario == "stress" ? 25 : 8; |
| 40 | local-declaration | 지역 변수를 선언합니다: var spacing = n == 25 ? .16 : .5; |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: n = _scenario == "stress" ? 25 : 8 |
| 40 | variable-initializer | 변수의 초기값을 지정합니다: spacing = n == 25 ? .16 : .5 |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_CONTEXT("SIM_A3_REVIEW", "SIM-RUN-" + Guid.NewGuid().ToString("N"), "SIM-INITIAL", "SIM-DESIGN-UM-v1") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 41 | local-declaration | 지역 변수를 선언합니다: var context = _imported?.Context ?? new ST_MANUAL_CONTEXT("SIM_A3_REVIEW", "SIM-RUN-" + Guid.NewGuid().ToString("N"), "SIM-INITIAL", "SIM-DESIGN-UM-v1"); |
| 41 | variable-initializer | 변수의 초기값을 지정합니다: context = _imported?.Context ?? new ST_MANUAL_CONTEXT("SIM_A3_REVIEW", "SIM-RUN-" + Guid.NewGuid().ToString("N"), "SIM-INITIAL", "SIM-DESIGN-UM-v1") |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<ST_MANUAL_POINT>(16 * n * n) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _truth.Clear() |
| 42 | local-declaration | 지역 변수를 선언합니다: var points = new List<ST_MANUAL_POINT>(16 * n * n); |
| 42 | variable-initializer | 변수의 초기값을 지정합니다: points = new List<ST_MANUAL_POINT>(16 * n * n) |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: cell = 1 |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: row = 0 |
| 43 | variable-initializer | 변수의 초기값을 지정합니다: col = 0 |
| 43 | for | 초기화·조건·증감이 있는 반복입니다: for (var cell = 1; cell <= 16; cell++) |
| 43 | for | 초기화·조건·증감이 있는 반복입니다: for (var row = 0; row < n; row++) |
| 43 | for | 초기화·조건·증감이 있는 반복입니다: for (var col = 0; col < n; col++) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 45 | local-declaration | 지역 변수를 선언합니다: var head = (cell - 1) % 8 + 1; |
| 45 | local-declaration | 지역 변수를 선언합니다: var shot = row * n + col + 1; |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: head = (cell - 1) % 8 + 1 |
| 45 | variable-initializer | 변수의 초기값을 지정합니다: shot = row * n + col + 1 |
| 46 | local-declaration | 지역 변수를 선언합니다: var key = $"C{cell}/H{head}/S{shot}/B11"; |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: key = $"C{cell}/H{head}/S{shot}/B11" |
| 47 | local-declaration | 지역 변수를 선언합니다: var u = (double)col / (n - 1); |
| 47 | local-declaration | 지역 변수를 선언합니다: var v = (double)row / (n - 1); |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: u = (double)col / (n - 1) |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: v = (double)row / (n - 1) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sin(u * Math.PI) |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(-(1.2 + .13 * (cell % 4) + .7 * Math.Sin(u * Math.PI) + .55 * v), -(-1.4 + .11 * (cell % 5) + .5 * Math.Cos(u * Math.PI) - .45 * v)) |
| 48 | local-declaration | 지역 변수를 선언합니다: var truth = new ST_MANUAL_OFFSET(-(1.2 + .13 * (cell % 4) + .7 * Math.Sin(u * Math.PI) + .55 * v), -(-1.4 + .11 * (cell % 5) + .5 * Math.Cos(u * Math.PI) - .45 * v)); |
| 48 | variable-initializer | 변수의 초기값을 지정합니다: truth = new ST_MANUAL_OFFSET(-(1.2 + .13 * (cell % 4) + .7 * Math.Sin(u * Math.PI) + .55 * v), -(-1.4 + .11 * (cell % 5) + .5 * Math.Cos(u * Math.PI) - .45 * v)) |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Cos(u * Math.PI) |
| 50 | assignment | 값을 대상에 대입합니다: _truth[key] = truth |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_POINT(key, cell, head, shot, 11, ((cell - 1) % 4) * 40 + col * spacing, (cell - 1) / 4 * 40 + row * spacing) { Row = row, Column = col, Masked = row == 0 && col == 0 } |
| 51 | local-declaration | 지역 변수를 선언합니다: var p = new ST_MANUAL_POINT(key, cell, head, shot, 11, ((cell - 1) % 4) * 40 + col * spacing, (cell - 1) / 4 * 40 + row * spacing) { Row = row, Column = col, Masked = row == 0 && col == 0 }; |
| 51 | variable-initializer | 변수의 초기값을 지정합니다: p = new ST_MANUAL_POINT(key, cell, head, shot, 11, ((cell - 1) % 4) * 40 + col * spacing, (cell - 1) / 4 * 40 + row * spacing) { Row = row, Column = col, Masked = row == 0 && col == 0 } |
| 53 | assignment | 값을 대상에 대입합니다: Row = row |
| 53 | assignment | 값을 대상에 대입합니다: Column = col |
| 53 | assignment | 값을 대상에 대입합니다: Masked = row == 0 && col == 0 |
| 54 | if | 조건에 따라 분기합니다: if (!p.Masked && !(_scenario != "good" && shot % 23 == 0)) |
| 56 | if | 조건에 따라 분기합니다: if (_scenario != "good" && shot % 37 == 0) |
| 57 | assignment | 값을 대상에 대입합니다: Judge = "ERROR" |
| 57 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 57 | assignment | 값을 대상에 대입합니다: p = p with { Judge = "ERROR", Source = "MEASURED", OriginalMeasurement = new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "SIM 촬영 오류" }, MeasurementVersion = 1 } |
| 57 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "SIM 촬영 오류" } |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new("ERROR", null, null, "", context.RecipeId, context.RunId, context.CoordinateSignature) { RawData = "SIM 촬영 오류" } |
| 58 | assignment | 값을 대상에 대입합니다: RawData = "SIM 촬영 오류" |
| 58 | assignment | 값을 대상에 대입합니다: MeasurementVersion = 1 |
| 59 | else | 앞 조건이 거짓인 경로입니다: else |
| 61 | assignment | 값을 대상에 대입합니다: XUm = -(11 + cell / 10.0) |
| 61 | conditional-expression | 조건에 따라 결과식을 선택합니다: _scenario != "good" && shot % 11 == 0 ? truth with { XUm = -(11 + cell / 10.0) } : truth |
| 61 | local-declaration | 지역 변수를 선언합니다: var error = _scenario != "good" && shot % 11 == 0 ? truth with { XUm = -(11 + cell / 10.0) } : truth; |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: error = _scenario != "good" && shot % 11 == 0 ? truth with { XUm = -(11 + cell / 10.0) } : truth |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measure(context, p.Key, error) |
| 62 | local-declaration | 지역 변수를 선언합니다: var m = Measure(context, p.Key, error); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: m = Measure(context, p.Key, error) |
| 63 | assignment | 값을 대상에 대입합니다: p = p with { Judge = m.Judge, Source = "MEASURED", ErrorXUm = error.XUm, ErrorYUm = error.YUm, OriginalMeasurement = m, MeasurementVersion = 1 } |
| 63 | assignment | 값을 대상에 대입합니다: Judge = m.Judge |
| 63 | assignment | 값을 대상에 대입합니다: Source = "MEASURED" |
| 63 | assignment | 값을 대상에 대입합니다: ErrorXUm = error.XUm |
| 63 | assignment | 값을 대상에 대입합니다: ErrorYUm = error.YUm |
| 63 | assignment | 값을 대상에 대입합니다: OriginalMeasurement = m |
| 63 | assignment | 값을 대상에 대입합니다: MeasurementVersion = 1 |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Add(p) |
| 68 | assignment | 값을 대상에 대입합니다: _values = points.ToDictionary(p => p.Key, p => _imported?.ActiveValuesByPointKey.GetValueOrDefault(p.Key) ?? ST_MANUAL_OFFSET.Zero) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.ToDictionary(p => p.Key, p => _imported?.ActiveValuesByPointKey.GetValueOrDefault(p.Key) ?? ST_MANUAL_OFFSET.Zero) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ActiveValuesByPointKey.GetValueOrDefault(p.Key) |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_LIMITS(30, 200, 5) |
| 69 | local-declaration | 지역 변수를 선언합니다: var limits = new ST_MANUAL_LIMITS(30, 200, 5); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: limits = new ST_MANUAL_LIMITS(30, 200, 5) |
| 77 | assignment | 값을 대상에 대입합니다: _source = new(context, points, new Dictionary<string, ST_MANUAL_OFFSET>(_values), limits, Field, 5, 5, "", $"SIM · {_scenario} · {points.Count:N0}점 · 설비와 활성 보정 미연결") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(context, points, new Dictionary<string, ST_MANUAL_OFFSET>(_values), limits, Field, 5, 5, "", $"SIM · {_scenario} · {points.Count:N0}점 · 설비와 활성 보정 미연결") |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>(_values) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(_source) |
| 78 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(_source); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadAsync"]
 N0["L39 if"]
 M -->|포함| N0
 N1["L43 for"]
 M -->|포함| N1
 N2["L43 for"]
 M -->|포함| N2
 N3["L43 for"]
 M -->|포함| N3
 N4["L54 if"]
 N1 -->|포함| N4
 N5["L56 if"]
 N4 -->|포함| N5
 N6["L59 else"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Field` · L70–76

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:70–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L70-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT Field(Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET, Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT | None | False /  |
| f | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |
| l | Drilling.Common.Review.ManualInspection.ST_MANUAL_LIMITS | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 74 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_FIELD_RESULT.ST_MANUAL_FIELD_RESULT(bool, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:257 |
| 74 | Math.Abs | resolved | double System.Math.Abs(double) |
| 74 | Math.Abs | resolved | double System.Math.Abs(double) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 72 | local-declaration | 지역 변수를 선언합니다: var x = (p.Column - (n - 1) / 2.0) * spacing + f.XUm / 1000; |
| 72 | variable-initializer | 변수의 초기값을 지정합니다: x = (p.Column - (n - 1) / 2.0) * spacing + f.XUm / 1000 |
| 73 | local-declaration | 지역 변수를 선언합니다: var y = (p.Row - (n - 1) / 2.0) * spacing + f.YUm / 1000; |
| 73 | variable-initializer | 변수의 초기값을 지정합니다: y = (p.Row - (n - 1) / 2.0) * spacing + f.YUm / 1000 |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(x) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(y) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Math.Abs(x) <= l.FieldWidthMm / 2 && Math.Abs(y) <= l.FieldWidthMm / 2, "SIM Field 범위 확인") { ScannerXMm = x, ScannerYMm = y } |
| 74 | return | 호출자에게 값 또는 제어를 반환합니다: return new(Math.Abs(x) <= l.FieldWidthMm / 2 && Math.Abs(y) <= l.FieldWidthMm / 2, "SIM Field 범위 확인") { ScannerXMm = x, ScannerYMm = y }; |
| 75 | assignment | 값을 대상에 대입합니다: ScannerXMm = x |
| 75 | assignment | 값을 대상에 대입합니다: ScannerYMm = y |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardOperation` · L80–80

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.GuardOperation() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `EnsureCurrentAsync` · L81–82

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:81–82](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L81-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L85-L85) | EnsureCurrentAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 82 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 82 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SIM Run이 다릅니다.") |
| 82 | if | 조건에 따라 분기합니다: if (_source?.Context.RunId != source.Context.RunId) |
| 82 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |
| 82 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SIM Run이 다릅니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["EnsureCurrentAsync"]
 N0["L82 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ReadCurrentPositionAsync` · L83–88

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:83–88](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L83-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ReadCurrentPositionAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionPosition> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 85 | EnsureCurrentAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.EnsureCurrentAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:81 |
| 86 | source.Points.FirstOrDefault | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT? System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.FirstOrDefault<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 87 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | await | 비동기 완료를 기다립니다: await EnsureCurrentAsync(source,token) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: EnsureCurrentAsync(source,token) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.FirstOrDefault(point=>point.Key==_positionKey) |
| 86 | local-declaration | 지역 변수를 선언합니다: var point=source.Points.FirstOrDefault(point=>point.Key==_positionKey); |
| 86 | variable-initializer | 변수의 초기값을 지정합니다: point=source.Points.FirstOrDefault(point=>point.Key==_positionKey) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(null,double.NaN,double.NaN) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.Key,point.XMm,point.YMm) |
| 87 | conditional-expression | 조건에 따라 결과식을 선택합니다: point is null?new(null,double.NaN,double.NaN):new(point.Key,point.XMm,point.YMm) |
| 87 | return | 호출자에게 값 또는 제어를 반환합니다: return point is null?new(null,double.NaN,double.NaN):new(point.Key,point.XMm,point.YMm); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecutePointAsync` · L89–107

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:89–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L89-L107)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| key | string | None | False /  |
| kind | Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L127-L127) | ExecutePointAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 92 | new OperationCanceledException | resolved | System.OperationCanceledException.OperationCanceledException(string?, System.Threading.CancellationToken) |
| 94 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 95 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 95 | Math.Max | resolved | int System.Math.Max(int, int) |
| 96 | progress | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 98 | new InvalidDataException | resolved | System.IO.InvalidDataException.InvalidDataException(string?) |
| 98 | new TimeoutException | resolved | System.TimeoutException.TimeoutException(string?) |
| 99 | source.Points.First | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT System.Collections.Generic.IEnumerable<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>.First<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT>(System.Func<Drilling.Common.Review.ManualInspection.ST_MANUAL_POINT, bool>) |
| 104 | new ST_MANUAL_OFFSET | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET.ST_MANUAL_OFFSET(double, double) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:6 |
| 106 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Measure | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Measure(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:143 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new OperationCanceledException("SIM STOP", token) |
| 92 | if | 조건에 따라 분기합니다: if (_stop) |
| 92 | throw | 예외를 발생/전달합니다: throw new OperationCanceledException("SIM STOP", token); |
| 93 | if | 조건에 따라 분기합니다: if (kind == EN_MANUAL_OPERATION_KIND.Measure && _positionKey != key) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("SIM 현재 위치와 선택점이 다릅니다. 먼저 해당 위치로 이동하세요.") |
| 94 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("SIM 현재 위치와 선택점이 다릅니다. 먼저 해당 위치로 이동하세요."); |
| 95 | await | 비동기 완료를 기다립니다: await Task.Delay(Math.Max(1, (int)(40 / _request.Speed)), token) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(Math.Max(1, (int)(40 / _request.Speed)), token) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Max(1, (int)(40 / _request.Speed)) |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: progress("SIM 이동/측정 · 설비 명령 없음") |
| 97 | if | 조건에 따라 분기합니다: if (_request.Fault != "NONE" && _attempt++ == _faultAt) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidDataException("SIM 결과 식별 정보 불일치") |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new TimeoutException("SIM " + _request.Fault) |
| 98 | conditional-expression | 조건에 따라 결과식을 선택합니다: _request.Fault == "UID_MISMATCH" ? new InvalidDataException("SIM 결과 식별 정보 불일치") : new TimeoutException("SIM " + _request.Fault) |
| 98 | throw | 예외를 발생/전달합니다: throw _request.Fault == "UID_MISMATCH" ? new InvalidDataException("SIM 결과 식별 정보 불일치") : new TimeoutException("SIM " + _request.Fault); |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Points.First(p => p.Key == key) |
| 99 | local-declaration | 지역 변수를 선언합니다: var point = source.Points.First(p => p.Key == key); |
| 99 | variable-initializer | 변수의 초기값을 지정합니다: point = source.Points.First(p => p.Key == key) |
| 100 | local-declaration | 지역 변수를 선언합니다: var truth = _truth[key]; |
| 100 | variable-initializer | 변수의 초기값을 지정합니다: truth = _truth[key] |
| 103 | conditional-expression | 조건에 따라 결과식을 선택합니다: _request.Scenario == "same" && point.OriginalMeasurement is { ErrorXUm: double x, ErrorYUm: double y } ? new ST_MANUAL_OFFSET(x, y) : truth |
| 103 | local-declaration | 지역 변수를 선언합니다: var error = _request.Scenario == "same" && point.OriginalMeasurement is { ErrorXUm: double x, ErrorYUm: double y } ? new ST_MANUAL_OFFSET(x, y) : truth; |
| 103 | variable-initializer | 변수의 초기값을 지정합니다: error = _request.Scenario == "same" && point.OriginalMeasurement is { ErrorXUm: double x, ErrorYUm: double y } ? new ST_MANUAL_OFFSET(x, y) : truth |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_MANUAL_OFFSET(x, y) |
| 105 | assignment | 값을 대상에 대입합니다: _positionKey = key |
| 105 | if | 조건에 따라 분기합니다: if (kind != EN_MANUAL_OPERATION_KIND.Measure) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(key, Measure(source.Context, key, error), point.XMm, point.YMm) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Measure(source.Context, key, error) |
| 106 | return | 호출자에게 값 또는 제어를 반환합니다: return new(key, Measure(source.Context, key, error), point.XMm, point.YMm); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecutePointAsync"]
 N0["L92 if"]
 M -->|포함| N0
 N1["L93 if"]
 M -->|포함| N1
 N2["L97 if"]
 M -->|포함| N2
 N3["L105 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L108–110

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:108–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L108-L110)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 110 | ExecuteFlyingAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:111 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,_=>{},token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L111–114

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:111–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L111-L114)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:110–110](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L110-L110) | ExecuteFlyingAsync | False |
| [tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs:123–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/ControllerHarness/RetryVisibilityCases.cs#L123-L124) | replay.ExecuteFlyingAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 114 | ExecuteFlyingAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:115 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 114 | await | 비동기 완료를 기다립니다: await ExecuteFlyingAsync(source,keys,measured,progress,activeTargets,_=>Task.CompletedTask,token) |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecuteFlyingAsync(source,keys,measured,progress,activeTargets,_=>Task.CompletedTask,token) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteFlyingAsync` · L115–132

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:115–132](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L115-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecuteFlyingAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyList<string>, System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>, System.Action<string>, System.Action<System.Collections.Generic.IReadOnlyList<string>>, System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| keys | System.Collections.Generic.IReadOnlyList<string> | None | False /  |
| measured | System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> | None | False /  |
| progress | System.Action<string> | None | False /  |
| activeTargets | System.Action<System.Collections.Generic.IReadOnlyList<string>> | None | False /  |
| afterLine | System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L114-L114) | ExecuteFlyingAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 123 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 126 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |
| 127 | measured | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.UI.Menu.Menus.CManualInspectionMeasurement>.Invoke(Drilling.UI.Menu.Menus.CManualInspectionMeasurement) |
| 127 | ExecutePointAsync | resolved | System.Threading.Tasks.Task<Drilling.UI.Menu.Menus.CManualInspectionMeasurement> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.ExecutePointAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, string, Drilling.Common.Review.ManualInspection.EN_MANUAL_OPERATION_KIND, System.Action<string>, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:89 |
| 128 | afterLine | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(System.Threading.CancellationToken) |
| 131 | activeTargets | resolved · 동적 구현 선택 가능 | void System.Action<System.Collections.Generic.IReadOnlyList<string>>.Invoke(System.Collections.Generic.IReadOnlyList<string>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 119 | try | 예외 처리 범위입니다: try |
| 121 | foreach | 컬렉션 요소를 순회합니다: foreach (var key in keys) |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets([key]) |
| 127 | await | 비동기 완료를 기다립니다: await ExecutePointAsync(source,key,EN_MANUAL_OPERATION_KIND.Flying,progress,token) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: measured(await ExecutePointAsync(source,key,EN_MANUAL_OPERATION_KIND.Flying,progress,token)) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExecutePointAsync(source,key,EN_MANUAL_OPERATION_KIND.Flying,progress,token) |
| 128 | await | 비동기 완료를 기다립니다: await afterLine(token) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: afterLine(token) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: activeTargets([]) |
| 131 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ExecuteFlyingAsync"]
 N0["L119 try"]
 M -->|포함| N0
 N1["L121 foreach"]
 N0 -->|포함| N1
 N2["L131 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SaveAsync` · L133–141

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:133–141](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L133-L141)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string> Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.SaveAsync(Drilling.UI.Menu.Menus.CManualInspectionSource, System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, string, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW>, System.Threading.CancellationToken, System.Collections.Generic.IReadOnlyDictionary<string, string>?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| source | Drilling.UI.Menu.Menus.CManualInspectionSource | None | False /  |
| values | System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET> | None | False /  |
| sourceIdentity | string | None | False /  |
| measuredRows | System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ManualInspection.ST_MANUAL_CANDIDATE_ROW> | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |
| consumedMeasurements | System.Collections.Generic.IReadOnlyDictionary<string, string>? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 137 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 137 | Guid.NewGuid().ToString | resolved | string System.Guid.ToString(string?) |
| 137 | Guid.NewGuid | resolved | System.Guid System.Guid.NewGuid() |
| 138 | CManualInspectionBackend.AtomicText | candidate | OverloadResolutionFailure |
| 138 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 138 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>(System.Collections.Generic.IReadOnlyDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>, System.Text.Json.JsonSerializerOptions?) |
| 139 | new | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>>) |
| 139 | new Dictionary<string, ST_MANUAL_OFFSET> | resolved | System.Collections.Generic.Dictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>.Dictionary(System.Collections.Generic.IDictionary<string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET>) |
| 140 | Task.FromResult | resolved | System.Threading.Tasks.Task<string> System.Threading.Tasks.Task.FromResult<string>(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid().ToString("N") |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Guid.NewGuid() |
| 137 | local-declaration | 지역 변수를 선언합니다: var id = "SIM-REV-" + Guid.NewGuid().ToString("N"); |
| 137 | variable-initializer | 변수의 초기값을 지정합니다: id = "SIM-REV-" + Guid.NewGuid().ToString("N") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.AtomicText(Path.Combine(StateDirectory, "Revisions", id + ".json"), JsonSerializer.Serialize(values)) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(StateDirectory, "Revisions", id + ".json") |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(values) |
| 139 | assignment | 값을 대상에 대입합니다: _values = new(values) |
| 139 | assignment | 값을 대상에 대입합니다: _source = _source! with { Context = _source.Context with { RevisionId = id }, Values = new Dictionary<string, ST_MANUAL_OFFSET>(_values) } |
| 139 | assignment | 값을 대상에 대입합니다: Context = _source.Context with { RevisionId = id } |
| 139 | assignment | 값을 대상에 대입합니다: RevisionId = id |
| 139 | assignment | 값을 대상에 대입합니다: Values = new Dictionary<string, ST_MANUAL_OFFSET>(_values) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(values) |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Dictionary<string, ST_MANUAL_OFFSET>(_values) |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.FromResult(id) |
| 140 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.FromResult(id); |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L142–142

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L142-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 142 | assignment | 값을 대상에 대입합니다: _stop = true |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Measure` · L143–148

[Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:143–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L143-L148)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT Drilling.UI.Menu.Menus.CManualInspectionReplayBackend.Measure(Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT, string, Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:294:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| c | Drilling.Common.Review.ManualInspection.ST_MANUAL_CONTEXT | None | False /  |
| key | string | None | False /  |
| error | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L62-L62) | Measure | False |
| [Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs#L106-L106) | Measure | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 145 | FormattableString.Invariant | resolved | string System.FormattableString.Invariant(System.FormattableString) |
| 146 | new | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_MEASUREMENT.ST_MANUAL_MEASUREMENT(string, double?, double?, string, string, string, string) · Drilling.Common/Review/ManualInspection/CManualInspectionModels.cs:27 |
| 146 | Math.Abs | resolved | double System.Math.Abs(double) |
| 146 | Math.Abs | resolved | double System.Math.Abs(double) |
| 147 | CManualInspectionBackend.Digest | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FormattableString.Invariant($"SIM-DESIGN-UM:{error.XUm:R},{error.YUm:R}") |
| 145 | local-declaration | 지역 변수를 선언합니다: var raw = FormattableString.Invariant($"SIM-DESIGN-UM:{error.XUm:R},{error.YUm:R}"); |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: raw = FormattableString.Invariant($"SIM-DESIGN-UM:{error.XUm:R},{error.YUm:R}") |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(error.XUm) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(error.YUm) |
| 146 | conditional-expression | 조건에 따라 결과식을 선택합니다: Math.Abs(error.XUm) <= 5 && Math.Abs(error.YUm) <= 5 ? "OK" : "NG" |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(Math.Abs(error.XUm) <= 5 && Math.Abs(error.YUm) <= 5 ? "OK" : "NG", error.XUm, error.YUm, CManualInspectionBackend.Digest(c.RunId + key + raw), c.RecipeId, c.RunId, c.CoordinateSignature) { RawData = raw } |
| 146 | return | 호출자에게 값 또는 제어를 반환합니다: return new(Math.Abs(error.XUm) <= 5 && Math.Abs(error.YUm) <= 5 ? "OK" : "NG", error.XUm, error.YUm, CManualInspectionBackend.Digest(c.RunId + key + raw), c.RecipeId, c.RunId, c.CoordinateSignature) { RawData = raw }; |
| 147 | assignment | 값을 대상에 대입합니다: RawData = raw |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionBackend.Digest(c.RunId + key + raw) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CManualInspectionReplayBackend.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
