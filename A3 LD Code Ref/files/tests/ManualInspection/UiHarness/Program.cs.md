# tests/ManualInspection/UiHarness/Program.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 9864b096b93ac57652014d5b64393d6f3bd50097 |
| 원본 SHA256 | 5c116d14d8ff595e9f18a6393e39b50604e1dcff702babf423ba8547403265d0 |
| 파일 분류 | code |
| 원본 크기/행 | 41,693 bytes / 368 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../../diagrams/files/b5201b678fdda0f0ee7c.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| FakeController | ClassDeclaration | 15–24 | FakeController: IManualInspectionController |
| Program | ClassDeclaration | 26–368 | Program |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Snapshot | PropertyDeclaration | L17–17 | Drilling.UI.Views.CManualInspectionUiSnapshot FakeController.Snapshot |
| get_Snapshot | GetAccessorDeclaration | L17–17 | Drilling.UI.Views.CManualInspectionUiSnapshot FakeController.Snapshot.get |
| set_Snapshot | SetAccessorDeclaration | L17–17 | void FakeController.Snapshot.set |
| Changed | EventFieldDeclaration | L18–18 | System.EventHandler? FakeController.Changed |
| Calls | PropertyDeclaration | L19–19 | System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)> FakeController.Calls |
| get_Calls | GetAccessorDeclaration | L19–19 | System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)> FakeController.Calls.get |
| OnExecute | PropertyDeclaration | L20–20 | System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>? FakeController.OnExecute |
| get_OnExecute | GetAccessorDeclaration | L20–20 | System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>? FakeController.OnExecute.get |
| set_OnExecute | SetAccessorDeclaration | L20–20 | void FakeController.OnExecute.set |
| ExecuteAsync | MethodDeclaration | L21–22 | System.Threading.Tasks.Task FakeController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| Replace | MethodDeclaration | L23–23 | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| Checks | FieldDeclaration | L28–28 | System.Collections.Generic.List<object> Program.Checks |
| _output | FieldDeclaration | L29–29 | string Program._output |
| _uiSource | FieldDeclaration | L30–30 | string Program._uiSource |
| _application | FieldDeclaration | L31–31 | Application Program._application |
| _failures | FieldDeclaration | L32–32 | int Program._failures |
| Main | MethodDeclaration | L34–165 | int Program.Main(string[]) |
| IntegrationImpact | MethodDeclaration | L166–236 | int Program.IntegrationImpact() |
| Rejects | MethodDeclaration | L237–237 | bool Program.Rejects(System.Action) |
| SyncLevels | MethodDeclaration | L238–320 | int Program.SyncLevels() |
| Brush | LocalFunctionStatement | L261–261 | string Brush(Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot?) |
| LoadResources | MethodDeclaration | L321–334 | void Program.LoadResources(string) |
| Snapshot | MethodDeclaration | L335–349 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.Snapshot(int) |
| ResourceColor | MethodDeclaration | L350–350 | string Program.ResourceColor(string) |
| Render | MethodDeclaration | L351–355 | void Program.Render(FrameworkElement, string) |
| Pump | MethodDeclaration | L356–359 | void Program.Pump() |
| Private | MethodDeclaration | L360–360 | object Program.Private(object, string) |
| Slots | MethodDeclaration | L361–363 | System.Collections.Generic.Dictionary<string, Rect> Program.Slots(object) |
| Field | MethodDeclaration | L364–364 | T Program.Field<T>(object, string) |
| Set | MethodDeclaration | L365–365 | void Program.Set(object, string, object) |
| Invoke | MethodDeclaration | L366–366 | object? Program.Invoke(object, string, params object[]) |
| Test | MethodDeclaration | L367–367 | void Program.Test(string, bool, object?) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `Snapshot` · L17–17

[tests/ManualInspection/UiHarness/Program.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot FakeController.Snapshot |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Snapshot` · L17–17

[tests/ManualInspection/UiHarness/Program.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot FakeController.Snapshot.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Snapshot` · L17–17

[tests/ManualInspection/UiHarness/Program.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void FakeController.Snapshot.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `Changed` · L18–18

[tests/ManualInspection/UiHarness/Program.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? FakeController.Changed |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Calls` · L19–19

[tests/ManualInspection/UiHarness/Program.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)> FakeController.Calls |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Calls` · L19–19

[tests/ManualInspection/UiHarness/Program.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)> FakeController.Calls.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `OnExecute` · L20–20

[tests/ManualInspection/UiHarness/Program.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>? FakeController.OnExecute |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>? |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_OnExecute` · L20–20

[tests/ManualInspection/UiHarness/Program.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>? FakeController.OnExecute.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>? |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_OnExecute` · L20–20

[tests/ManualInspection/UiHarness/Program.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void FakeController.OnExecute.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ExecuteAsync` · L21–22

[tests/ManualInspection/UiHarness/Program.cs:21–22](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L21-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task FakeController.ExecuteAsync(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION | None | False /  |
| request | Drilling.UI.Views.CManualInspectionUiRequest | None | False /  |
| cancellationToken | System.Threading.CancellationToken | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | Calls.Add | resolved | void System.Collections.Generic.List<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Add((Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)) |
| 22 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action<Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest>.Invoke(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiRequest) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Calls.Add((action, request)) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(action,request) |
| 22 | return | 호출자에게 값 또는 제어를 반환합니다: return Task.CompletedTask; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Replace` · L23–23

[tests/ManualInspection/UiHarness/Program.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:359:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CManualInspectionUiSnapshot | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L83-L83) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs:128–128](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkFinalConsistencyCases.cs#L128-L128) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L49-L49) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L52-L52) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L53-L53) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:56–56](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L56-L56) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L66-L66) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L68-L68) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L75-L75) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L76-L76) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L81-L81) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L83-L83) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L85-L85) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L90-L90) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L93-L93) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L99-L99) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/BulkHistoryCases.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/BulkHistoryCases.cs#L102-L102) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L70-L70) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L73-L73) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L103-L103) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L106-L106) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:107–107](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L107-L107) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs:127–127](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellCsvWorkflowCases.cs#L127-L127) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L126-L126) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L162-L162) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L196-L196) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L207-L207) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L208-L208) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L227-L227) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CellOverviewCases.cs:235–235](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CellOverviewCases.cs#L235-L235) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L103-L103) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L145-L145) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/CoverageCompactCases.cs:175–175](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/CoverageCompactCases.cs#L175-L175) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L78-L78) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L83-L83) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L85-L85) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ExistingFinalCsvCases.cs#L87-L87) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/FinalOffsetCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L63-L63) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/FinalOffsetCases.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/FinalOffsetCases.cs#L68-L68) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:50–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L50-L51) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L55-L55) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L57-L57) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:60–60](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L60-L60) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L78-L78) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L96-L96) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:102–102](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L102-L102) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/HardeningCases.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/HardeningCases.cs#L105-L105) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:40–40](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L40-L40) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L55-L55) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L58-L58) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L61-L61) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L66-L66) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L71-L71) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L77-L77) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L78-L78) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:112–112](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L112-L112) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L116-L116) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:148–148](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L148-L148) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:150–150](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L150-L150) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:152–152](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L152-L152) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:154–154](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L154-L154) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/LocateCellBulkCases.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/LocateCellBulkCases.cs#L156-L156) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L100-L100) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L104-L104) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L124-L124) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MapFirstCases.cs:163–163](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MapFirstCases.cs#L163-L163) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L47-L47) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:50–50](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L50-L50) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L52-L52) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L61-L61) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L66-L66) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/MeasurementWorkflowCases.cs#L78-L78) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L23-L23) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/OffsetInitCases.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/OffsetInitCases.cs#L31-L31) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:49–49](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L49-L49) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L61-L61) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L71-L71) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L77-L77) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L79-L79) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:156–156](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L156-L156) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:158–158](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L158-L158) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L160-L160) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/PerformanceProgressCases.cs:162–162](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/PerformanceProgressCases.cs#L162-L162) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:97–97](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L97-L97) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L99-L99) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:101–101](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L101-L101) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:126–126](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L126-L126) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L137-L137) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:140–140](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L140-L140) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:144–144](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L144-L144) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:149–149](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L149-L149) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:197–197](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L197-L197) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:200–200](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L200-L200) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L206-L206) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L211-L211) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:224–224](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L224-L224) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:257–257](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L257-L257) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L275-L275) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:296–296](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L296-L296) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/Program.cs:304–304](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L304-L304) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L51-L51) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:55–55](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L55-L55) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L91-L91) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:96–96](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L96-L96) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/ReplacementWorkflowCases.cs#L99-L99) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L59-L59) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L61-L61) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:69–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L69-L70) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L76-L76) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L81-L81) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:103–103](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L103-L103) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L106-L106) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:171–171](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L171-L171) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L181-L181) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L190-L190) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:198–198](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L198-L198) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:206–206](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L206-L206) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L207-L207) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L218-L218) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:220–220](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L220-L220) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs:222–222](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeApplyCases.cs#L222-L222) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:42–42](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L42-L42) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:53–53](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L53-L53) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:57–57](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L57-L57) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L59-L59) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L63-L63) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:66–66](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L66-L66) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L70-L70) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/RepresentativeCases.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/RepresentativeCases.cs#L79-L79) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/SidePanelsCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L92-L92) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/SidePanelsCases.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/SidePanelsCases.cs#L100-L100) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L84-L84) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L92-L92) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L129-L129) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:181–181](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L181-L181) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:185–186](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L185-L186) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L190-L190) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:244–244](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L244-L244) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:279–279](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L279-L279) | fake.Replace | False |
| [tests/ManualInspection/UiHarness/VisualUsabilityCases.cs:301–301](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/VisualUsabilityCases.cs#L301-L301) | fake.Replace | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 23 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 23 | assignment | 값을 대상에 대입합니다: Snapshot = value |
| 23 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Checks` · L28–28

[tests/ManualInspection/UiHarness/Program.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.List<object> Program.Checks |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | System.Collections.Generic.List<object> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | variable-initializer | 변수의 초기값을 지정합니다: Checks = [] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_output` · L29–29

[tests/ManualInspection/UiHarness/Program.cs:29–29](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L29-L29)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program._output |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 29 | variable-initializer | 변수의 초기값을 지정합니다: _output = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_uiSource` · L30–30

[tests/ManualInspection/UiHarness/Program.cs:30–30](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L30-L30)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program._uiSource |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 30 | variable-initializer | 변수의 초기값을 지정합니다: _uiSource = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_application` · L31–31

[tests/ManualInspection/UiHarness/Program.cs:31–31](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L31-L31)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Application Program._application |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Application |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: _application = null! |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_failures` · L32–32

[tests/ManualInspection/UiHarness/Program.cs:32–32](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L32-L32)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program._failures |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Main` · L34–165

[tests/ManualInspection/UiHarness/Program.cs:34–165](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L34-L165)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.Main(string[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| args | string[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 37 | Console.Error.WriteLine | resolved · 동적 구현 선택 가능 | void System.IO.TextWriter.WriteLine(string?) |
| 38 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 38 | Path.GetFullPath | resolved | string System.IO.Path.GetFullPath(string) |
| 38 | Directory.CreateDirectory | resolved | System.IO.DirectoryInfo System.IO.Directory.CreateDirectory(string) |
| 39 | new Application | unresolved | None |
| 41 | SynchronizationContext.SetSynchronizationContext | candidate | OverloadResolutionFailure |
| 41 | new DispatcherSynchronizationContext | unresolved | None |
| 42 | SyncLevels | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | CoverageCompact | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Hardening | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | VisualUsability | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | MapFirst | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | CellOverview | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | OffsetInit | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | MeasurementWorkflow | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | BulkHistory | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | Representative | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | SidePanels | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | FinalOffsetCases | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | ExistingFinalCsv | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | RepresentativeApply | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | BulkFinalConsistency | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | CellCsvWorkflow | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | ReplacementWorkflow | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | PerformanceProgress | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | LocateCellBulk | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 42 | IntegrationImpact | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 45 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 46 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 46 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 47 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 48 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 49 | new Window | unresolved | None |
| 50 | window.Show | unresolved | None |
| 50 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 50 | view.UpdateLayout | unresolved | None |
| 53 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 53 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 54 | Test | candidate | OverloadResolutionFailure |
| 55 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 55 | Field<IManualInspectionController> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 56 | ((TextBlock)view.FindName("ContextText")).Text.Contains | unresolved | None |
| 56 | view.FindName | unresolved | None |
| 57 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 57 | ((ComboBox)view.FindName("CellFilter")).SelectionBoxItem.ToString | unresolved | None |
| 57 | view.FindName | unresolved | None |
| 58 | Render | candidate | OverloadResolutionFailure |
| 59 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 59 | ResourceColor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 60 | view.InvalidateVisual | unresolved | None |
| 60 | view.UpdateLayout | unresolved | None |
| 60 | Render | candidate | OverloadResolutionFailure |
| 61 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 61 | ResourceColor | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | view.FindName | unresolved | None |
| 62 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | ((FrameworkElement)view.FindName("CorrectionSection")).BringIntoView | unresolved | None |
| 62 | view.FindName | unresolved | None |
| 62 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 62 | Render | candidate | OverloadResolutionFailure |
| 63 | view.FindName | unresolved | None |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | ((FrameworkElement)view.FindName("ScatterPlot")).BringIntoView | unresolved | None |
| 63 | view.FindName | unresolved | None |
| 63 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 63 | Render | candidate | OverloadResolutionFailure |
| 64 | view.FindName | unresolved | None |
| 64 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | ((FrameworkElement)view.FindName("ResultGrid")).BringIntoView | unresolved | None |
| 64 | view.FindName | unresolved | None |
| 64 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 64 | Render | candidate | OverloadResolutionFailure |
| 65 | ((ScrollViewer)view.FindName("WorkspaceScroll")).ScrollToTop | unresolved | None |
| 65 | view.FindName | unresolved | None |
| 65 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 66 | view.FindName | unresolved | None |
| 67 | view.FindName | unresolved | None |
| 68 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 69 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 70 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 71 | Math.Abs | resolved | double System.Math.Abs(double) |
| 71 | Math.Sqrt | resolved | double System.Math.Sqrt(double) |
| 72 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:366 |
| 72 | new Point | unresolved | None |
| 72 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 73 | Math.Abs | resolved | double System.Math.Abs(double) |
| 74 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:366 |
| 74 | new Point | unresolved | None |
| 75 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 76 | map.ZoomAt | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ZoomAt(double, Point) · Drilling.UI/Views/CManualInspectionMapControl.cs:366 |
| 76 | new Point | unresolved | None |
| 77 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 77 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:336 |
| 78 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 80 | map.PanBy | resolved | void Drilling.UI.Views.CManualInspectionMapControl.PanBy(Vector) · Drilling.UI/Views/CManualInspectionMapControl.cs:353 |
| 80 | new Vector | unresolved | None |
| 80 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | Field<Vector> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 81 | new Vector | unresolved | None |
| 82 | map.ResetView | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ResetView() · Drilling.UI/Views/CManualInspectionMapControl.cs:336 |
| 82 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 84 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 85 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 85 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 86 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 86 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 86 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 87 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 88 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 88 | Field<HashSet<string>>(view, "_selected").SetEquals | resolved | bool System.Collections.Generic.HashSet<string>.SetEquals(System.Collections.Generic.IEnumerable<string>) |
| 88 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 89 | map.SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1560 |
| 89 | new Rect | unresolved | None |
| 89 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 90 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 91 | map.SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1560 |
| 91 | new Rect | unresolved | None |
| 91 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 92 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 93 | selected.Add | resolved | bool System.Collections.Generic.HashSet<string>.Add(string) |
| 93 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 94 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 94 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 95 | map.ContextMenu!.Items.OfType<MenuItem>().Count | unresolved | None |
| 95 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 95 | x.Header.ToString()!.StartsWith | unresolved | None |
| 95 | x.Header.ToString | unresolved | None |
| 97 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 97 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 97 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 98 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 98 | map.ContextMenu!.Items.OfType<MenuItem>().All | unresolved | None |
| 98 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 99 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 99 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 99 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 100 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 100 | map.ContextMenu!.Items.OfType<MenuItem>().Where(x => x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; x.Header.ToString()!.Contains("현재 위치")).All | unresolved | None |
| 100 | map.ContextMenu!.Items.OfType<MenuItem>().Where | unresolved | None |
| 100 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 100 | x.Header.ToString()!.StartsWith | unresolved | None |
| 100 | x.Header.ToString | unresolved | None |
| 100 | x.Header.ToString()!.Contains | unresolved | None |
| 100 | x.Header.ToString | unresolved | None |
| 101 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 101 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 102 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count | resolved | int System.Collections.Generic.IEnumerable<object>.Count<object>() |
| 102 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 102 | view.FindName | unresolved | None |
| 103 | Invoke | candidate | OverloadResolutionFailure |
| 103 | new RoutedEventArgs | unresolved | None |
| 104 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | Field<HashSet<string>>(view, "_selected").All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 104 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 104 | fake.Snapshot.Points.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 105 | Invoke | candidate | OverloadResolutionFailure |
| 105 | new RoutedEventArgs | unresolved | None |
| 106 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 106 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 107 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 108 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 109 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 110 | Slots(map).All | resolved | bool System.Collections.Generic.IEnumerable<System.Collections.Generic.KeyValuePair<string, Rect>>.All<System.Collections.Generic.KeyValuePair<string, Rect>>(System.Func<System.Collections.Generic.KeyValuePair<string, Rect>, bool>) |
| 110 | Slots | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 111 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 112 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | Field<HashSet<int>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 113 | cells.Clear | resolved | void System.Collections.Generic.HashSet<int>.Clear() |
| 113 | cells.UnionWith | resolved | void System.Collections.Generic.HashSet<int>.UnionWith(System.Collections.Generic.IEnumerable<int>) |
| 113 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 114 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 115 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 116 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 117 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 118 | ((Button)view.FindName("LoadRecipeButton")).RaiseEvent | unresolved | None |
| 118 | view.FindName | unresolved | None |
| 118 | new RoutedEventArgs | unresolved | None |
| 118 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 119 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 120 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 121 | view.FindName | unresolved | None |
| 123 | ((Task)Invoke(view, "ConfirmOperation", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, new[] { key1 }, fake.Snapshot.Version - 1, "P2P")!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 123 | ((Task)Invoke(view, "ConfirmOperation", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, new[] { key1 }, fake.Snapshot.Version - 1, "P2P")!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 123 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 124 | ((TextBlock)view.FindName("MessageText")).Text.Contains | unresolved | None |
| 124 | view.FindName | unresolved | None |
| 125 | fake.Snapshot.Points.Select((p, index) => index == 0 ? p with { IsMasked = true } : p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 125 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 126 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 126 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 127 | map.SelectRectangle | resolved | void Drilling.UI.Views.CManualInspectionMapControl.SelectRectangle(Rect, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:1560 |
| 127 | new Rect | unresolved | None |
| 127 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 128 | Field<HashSet<string>>(view, "_selected").Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 128 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 129 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 130 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 130 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 131 | Invoke | candidate | OverloadResolutionFailure |
| 131 | new RoutedEventArgs | unresolved | None |
| 132 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 132 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 133 | Invoke | candidate | OverloadResolutionFailure |
| 133 | new RoutedEventArgs | unresolved | None |
| 134 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 134 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 135 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 137 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 138 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 139 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 140 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 141 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 142 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 143 | fake.Snapshot.Points.Select((p, index) => index == 1 ? p with { OriginalXUm = 100 } : p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 143 | fake.Snapshot.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 144 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 145 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 145 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 146 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 147 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 148 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 149 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 149 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | view.FindName | unresolved | None |
| 150 | Field<string> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | view.FindName | unresolved | None |
| 150 | Field<bool> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 150 | Field<HashSet<string>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |
| 151 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 151 | view.UpdateLayout | unresolved | None |
| 151 | Render | candidate | OverloadResolutionFailure |
| 151 | watch.Stop | resolved | void System.Diagnostics.Stopwatch.Stop() |
| 152 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 152 | Field<Dictionary<string, CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 153 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 154 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 155 | view.FindName | unresolved | None |
| 156 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 156 | view.UpdateLayout | unresolved | None |
| 156 | Render | candidate | OverloadResolutionFailure |
| 157 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 157 | double.IsFinite | candidate | OverloadResolutionFailure |
| 158 | window.Close | unresolved | None |
| 158 | _application.Shutdown | unresolved | None |
| 160 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 160 | ex.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 163 | File.WriteAllText | unresolved | None |
| 163 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 163 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>>(<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>, System.Text.Json.JsonSerializerOptions?) |
| 163 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 164 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 164 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures>>(<anonymous type: bool passed,  tests, int failures>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.Error.WriteLine("Usage: UiHarness <repository/Drilling.UI> <private-output> [--integration-impact&#124;--sync-levels&#124;--coverage-compact&#124;--hardening&#124;--visual-usability&#124;--map-first&#124;--cell-overview&#124;--offset-init&#124;--measur… |
| 37 | if | 조건에 따라 분기합니다: if (args.Length is < 2 or > 3 &#124;&#124; args.Length == 3 && args[2] is not ("--integration-impact" or "--sync-levels" or "--coverage-compact" or "--hardening" or "--visual-usability" or "--map-first" or "--cell-overview" or "--offs…) |
| 37 | return | 호출자에게 값 또는 제어를 반환합니다: return 2; |
| 38 | assignment | 값을 대상에 대입합니다: _uiSource = Path.GetFullPath(args[0]) |
| 38 | assignment | 값을 대상에 대입합니다: _output = Path.GetFullPath(args[1]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(args[0]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFullPath(args[1]) |
| 38 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Directory.CreateDirectory(_output) |
| 39 | assignment | 값을 대상에 대입합니다: _application = new Application { ShutdownMode = ShutdownMode.OnExplicitShutdown } |
| 39 | assignment | 값을 대상에 대입합니다: ShutdownMode = ShutdownMode.OnExplicitShutdown |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Application { ShutdownMode = ShutdownMode.OnExplicitShutdown } |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SynchronizationContext.SetSynchronizationContext(new DispatcherSynchronizationContext(_application.Dispatcher)) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherSynchronizationContext(_application.Dispatcher) |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SyncLevels() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CoverageCompact() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Hardening() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: VisualUsability() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MapFirst() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellOverview() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OffsetInit() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementWorkflow() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkHistory() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Representative() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SidePanels() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FinalOffsetCases() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ExistingFinalCsv() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RepresentativeApply() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BulkFinalConsistency() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CellCsvWorkflow() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReplacementWorkflow() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PerformanceProgress() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LocateCellBulk() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: IntegrationImpact() |
| 42 | if | 조건에 따라 분기합니다: if (args.Length == 3) |
| 42 | return | 호출자에게 값 또는 제어를 반환합니다: return args[2] switch { "--sync-levels" => SyncLevels(), "--coverage-compact" => CoverageCompact(), "--hardening" => Hardening(), "--visual-usability" => VisualUsability(), "--map-first" => MapFirst(), "--cell-overview" => CellOve |
| 42 | switch-expression | 값별 결과식을 선택합니다: args[2] switch { "--sync-levels" => SyncLevels(), "--coverage-compact" => CoverageCompact(), "--hardening" => Hardening(), "--visual-usability" => VisualUsability(), "--map-first" => MapFirst(), "--cell-overview" => CellOverview() |
| 43 | try | 예외 처리 범위입니다: try |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(Snapshot(240)) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(240) |
| 46 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(Snapshot(240)); |
| 46 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(Snapshot(240)) |
| 47 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 47 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_,_,_) => true |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_,_,_) => true } |
| 47 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_,_,_) => true }; |
| 47 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_,_,_) => true } |
| 48 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 49 | assignment | 값을 대상에 대입합니다: Width = 1490 |
| 49 | assignment | 값을 대상에 대입합니다: Height = 1060 |
| 49 | assignment | 값을 대상에 대입합니다: Content = view |
| 49 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 49 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 49 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 49 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 49 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 49 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 1490, Height = 1060, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 49 | local-declaration | 지역 변수를 선언합니다: var window = new Window { Width = 1490, Height = 1060, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 49 | variable-initializer | 변수의 초기값을 지정합니다: window = new Window { Width = 1490, Height = 1060, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 50 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.UpdateLayout() |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetMapCellScope", 1) |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 54 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("native_view_loaded", view.IsLoaded) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("controller_attached", Field<IManualInspectionController>(view, "_controller") == fake) |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IManualInspectionController>(view, "_controller") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("loaded_recipe_context_is_visible", ((TextBlock)view.FindName("ContextText")).Text.Contains("Recipe A3_QA")) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("ContextText")).Text.Contains("Recipe A3_QA") |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ContextText") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("combo_uses_visible_label", ((ComboBox)view.FindName("CellFilter")).SelectionBoxItem.ToString() == "Cell 1") |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ComboBox)view.FindName("CellFilter")).SelectionBoxItem.ToString() |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CellFilter") |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-light.png") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("theme_light_background", ResourceColor("PanelBackgroundBrush") == "#FFFFFFFF") |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResourceColor("PanelBackgroundBrush") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.InvalidateVisual() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.UpdateLayout() |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-dark.png") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("theme_dark_background", ResourceColor("PanelBackgroundBrush") == "#FF20262D") |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResourceColor("PanelBackgroundBrush") |
| 62 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded = true |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((FrameworkElement)view.FindName("CorrectionSection")).BringIntoView() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-correction-dark.png") |
| 63 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ScatterSection")).IsExpanded = true |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterSection") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((FrameworkElement)view.FindName("ScatterPlot")).BringIntoView() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-scatter-dark.png") |
| 64 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ResultsSection")).IsExpanded = true |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultsSection") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((FrameworkElement)view.FindName("ResultGrid")).BringIntoView() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-results-dark.png") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ScrollViewer)view.FindName("WorkspaceScroll")).ScrollToTop() |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 65 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 66 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 66 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 67 | local-declaration | 지역 변수를 선언합니다: var scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot"); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: scatter = (CManualInspectionScatterControl)view.FindName("ScatterPlot") |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("drawn_map_geometry", ((IList)Private(map, "_hits")).Count > 0) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map, "_hits") |
| 69 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 69 | local-declaration | 지역 변수를 선언합니다: var originalSlots = Slots(map); |
| 69 | variable-initializer | 변수의 초기값을 지정합니다: originalSlots = Slots(map) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_current_cell_independent", scatter.Metrics.Total == 80) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("scatter_pop_sigma", Math.Abs(scatter.Metrics.SigmaX!.Value - Math.Sqrt(5.25)) < 1e-8) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(scatter.Metrics.SigmaX!.Value - Math.Sqrt(5.25)) |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Sqrt(5.25) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(1.25, new Point(170, 190)) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(170, 190) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("zoom_is_view_only", Math.Abs(map.Zoom - 1.25) < 1e-10 && fake.Calls.Count == 0) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Abs(map.Zoom - 1.25) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(1.25, new Point(100, 100)) |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(100, 100) |
| 74 | for | 초기화·조건·증감이 있는 반복입니다: for (var n = 0; n < 40; n++) |
| 74 | variable-initializer | 변수의 초기값을 지정합니다: n = 0 |
| 75 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("zoom_upper_bound", map.Zoom == 12) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ZoomAt(0.8, new Point(100, 100)) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Point(100, 100) |
| 76 | for | 초기화·조건·증감이 있는 반복입니다: for (var n = 0; n < 40; n++) |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: n = 0 |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("zoom_lower_bound", map.Zoom == 0.4) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("fit_reset", map.Zoom == 1) |
| 79 | local-declaration | 지역 변수를 선언합니다: var callsBeforePan = fake.Calls.Count; |
| 79 | variable-initializer | 변수의 초기값을 지정합니다: callsBeforePan = fake.Calls.Count |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.PanBy(new Vector(40, -40)) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(40, -40) |
| 80 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("pan_is_visual_only", Field<Vector>(map, "_pan") == new Vector(40, -40) && fake.Calls.Count == callsBeforePan) |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Vector>(map, "_pan") |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Vector(40, -40) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ResetView() |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 83 | local-declaration | 지역 변수를 선언합니다: var key1 = fake.Snapshot.Points[0].Key; |
| 83 | local-declaration | 지역 변수를 선언합니다: var key2 = fake.Snapshot.Points[1].Key; |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: key1 = fake.Snapshot.Points[0].Key |
| 83 | variable-initializer | 변수의 초기값을 지정합니다: key2 = fake.Snapshot.Points[1].Key |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([key1], key1)) |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([key1], key1) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([key2], key2, true, true)) |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([key2], key2, true, true) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ctrl_multiple_selection", Field<HashSet<string>>(view, "_selected").SetEquals([key1, key2])) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals([key1, key2]) |
| 86 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([key1], key1, true, true)) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([key1], key1, true, true) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ctrl_toggle_selection", Field<HashSet<string>>(view, "_selected").SetEquals([key2])) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").SetEquals([key2]) |
| 88 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.SelectRectangle(new Rect(0, 0, map.ActualWidth, map.ActualHeight), false) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, map.ActualWidth, map.ActualHeight) |
| 89 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("rectangle_selection_all_visible", Field<HashSet<string>>(view, "_selected").Count == 80) |
| 90 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.SelectRectangle(new Rect(-100, -100, 1, 1), false) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(-100, -100, 1, 1) |
| 91 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("empty_rectangle_clears_selection", Field<HashSet<string>>(view, "_selected").Count == 0) |
| 92 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: selected.Add(key1) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 93 | local-declaration | 지역 변수를 선언합니다: var selected = Field<HashSet<string>>(view, "_selected"); |
| 93 | variable-initializer | 변수의 초기값을 지정합니다: selected = Field<HashSet<string>>(view, "_selected") |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_retains_two_motion_operations_without_auto_correction", map.ContextMenu!.Items.OfType<MenuItem>().Count(x => x.IsEnabled && x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal)) == 2) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Count(x => x.IsEnabled && x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal)) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) |
| 95 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 96 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen = false |
| 97 | assignment | 값을 대상에 대입합니다: Version = 8 |
| 97 | assignment | 값을 대상에 대입합니다: IsBusy = true |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 8, IsBusy = true }) |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 98 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen = false |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_busy_disabled", map.ContextMenu!.Items.OfType<MenuItem>().All(x => !x.IsEnabled)) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().All(x => !x.IsEnabled) |
| 98 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 99 | assignment | 값을 대상에 대입합니다: Version = 9 |
| 99 | assignment | 값을 대상에 대입합니다: IsBusy = false |
| 99 | assignment | 값을 대상에 대입합니다: IsReadOnly = true |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 9, IsBusy = false, IsReadOnly = true }) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 100 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen = false |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_legacy_readonly_flag_does_not_disable_motion", map.ContextMenu!.Items.OfType<MenuItem>().Where(x => x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; x.Header.ToString()!.Contains("현재 위치"))… |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Where(x => x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; x.Header.ToString()!.Contains("현재 위치")).All(x => x.IsEnabled) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Where(x => x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) &#124;&#124; x.Header.ToString()!.Contains("현재 위치")) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.StartsWith("이동", StringComparison.Ordinal) |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("현재 위치") |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 101 | assignment | 값을 대상에 대입합니다: Version = 10 |
| 101 | assignment | 값을 대상에 대입합니다: IsReadOnly = false |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 10, IsReadOnly = false }) |
| 101 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("table_page_50", ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() == 50) |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().Count() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 102 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SelectNg_Click", view, new RoutedEventArgs()) |
| 103 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("visible_ng_selection_only", Field<HashSet<string>>(view, "_selected").All(k => fake.Snapshot.Points.Single(p => p.Key == k).WorkingJudge == "NG")) |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").All(k => fake.Snapshot.Points.Single(p => p.Key == k).WorkingJudge == "NG") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 104 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Single(p => p.Key == k) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ClearSelection_Click", view, new RoutedEventArgs()) |
| 105 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("clear_selection", Field<HashSet<string>>(view, "_selected").Count == 0) |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "NG") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 107 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 108 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ng_filter_does_not_shrink_scatter", scatter.Metrics.Total == 80) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ng_filter_leaves_slots", Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all").Count == 80 && Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_visible").Count < 80) |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_all") |
| 109 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(map, "_visible") |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("filter_keeps_exact_point_coordinates", Slots(map).All(p => originalSlots[p.Key] == p.Value)) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map).All(p => originalSlots[p.Key] == p.Value) |
| 110 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Slots(map) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "HEAD") |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterHead", 1) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 112 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("head_scope_across_cells", scatter.Metrics.Total == 120) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELLS") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<int>>(view, "_scatterCells") |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.Clear() |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cells.UnionWith([1, 3]) |
| 113 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 113 | local-declaration | 지역 변수를 선언합니다: var cells = Field<HashSet<int>>(view, "_scatterCells"); |
| 113 | variable-initializer | 변수의 초기값을 지정합니다: cells = Field<HashSet<int>>(view, "_scatterCells") |
| 114 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("selected_cells_scope", scatter.Metrics.Total == 160) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterOriginal", true) |
| 115 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("original_scatter_drops_proxy_mark", scatter.Metrics.ProxyCount == 0) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_judge", "ALL") |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 0) |
| 117 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("LoadRecipeButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LoadRecipeButton") |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 118 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 118 | local-declaration | 지역 변수를 선언합니다: var before = fake.Calls.Count; |
| 118 | variable-initializer | 변수의 초기값을 지정합니다: before = fake.Calls.Count |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("refresh_request_uses_controller", fake.Calls.Count == before + 1 && fake.Calls[^1].Action == EN_MANUAL_INSPECTION_UI_ACTION.Refresh) |
| 120 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("request_has_current_version", fake.Calls[^1].Request.ExpectedVersion == fake.Snapshot.Version) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("real_mode_has_no_injection_ui", view.FindName("SimulationOptions") is null) |
| 121 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SimulationOptions") |
| 122 | local-declaration | 지역 변수를 선언합니다: var callsBeforeStale = fake.Calls.Count; |
| 122 | variable-initializer | 변수의 초기값을 지정합니다: callsBeforeStale = fake.Calls.Count |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "ConfirmOperation", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, new[] { key1 }, fake.Snapshot.Version - 1, "P2P")!).GetAwaiter().GetResult() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view, "ConfirmOperation", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, new[] { key1 }, fake.Snapshot.Version - 1, "P2P")!).GetAwaiter() |
| 123 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ConfirmOperation", EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure, new[] { key1 }, fake.Snapshot.Version - 1, "P2P") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("stale_context_rejected_before_dialog", fake.Calls.Count == callsBeforeStale && ((TextBlock)view.FindName("MessageText")).Text.Contains("바뀌")) |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("MessageText")).Text.Contains("바뀌") |
| 124 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 125 | assignment | 값을 대상에 대입합니다: IsMasked = true |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select((p, index) => index == 0 ? p with { IsMasked = true } : p).ToArray() |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select((p, index) => index == 0 ? p with { IsMasked = true } : p) |
| 125 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 0 ? p with { IsMasked = true } : p |
| 125 | local-declaration | 지역 변수를 선언합니다: var masked = fake.Snapshot.Points.Select((p, index) => index == 0 ? p with { IsMasked = true } : p).ToArray(); |
| 125 | variable-initializer | 변수의 초기값을 지정합니다: masked = fake.Snapshot.Points.Select((p, index) => index == 0 ? p with { IsMasked = true } : p).ToArray() |
| 126 | assignment | 값을 대상에 대입합니다: Version = 11 |
| 126 | assignment | 값을 대상에 대입합니다: Points = masked |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 11, Points = masked }) |
| 126 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 1) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.SelectRectangle(new Rect(0, 0, map.ActualWidth, map.ActualHeight), false) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Rect(0, 0, map.ActualWidth, map.ActualHeight) |
| 127 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("rectangle_skips_masking", Field<HashSet<string>>(view, "_selected").Count == 79 && !Field<HashSet<string>>(view, "_selected").Contains(key1)) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected").Contains(key1) |
| 128 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([key1], key1)) |
| 129 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([key1], key1) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("masked_click_cannot_select", Field<HashSet<string>>(view, "_selected").Count == 0) |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_focusKey", fake.Snapshot.Points[23].Key) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetReference_Click", view, new RoutedEventArgs()) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("proxy_can_be_marked_representative", Field<string?>(view, "_representativeKey") == fake.Snapshot.Points[23].Key) |
| 132 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view, "_representativeKey") |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_focusKey", fake.Snapshot.Points[11].Key) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "SetReference_Click", view, new RoutedEventArgs()) |
| 133 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("direct_ng_can_be_representative", Field<string?>(view, "_representativeKey") == fake.Snapshot.Points[11].Key) |
| 134 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view, "_representativeKey") |
| 135 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("representative_does_not_mutate_original", fake.Snapshot.Points[11].OriginalJudge == "OK" && fake.Snapshot.Points[11].WorkingJudge == "NG") |
| 136 | assignment | 값을 대상에 대입합니다: BaseXUm = 4 |
| 136 | assignment | 값을 대상에 대입합니다: BaseYUm = 5 |
| 136 | assignment | 값을 대상에 대입합니다: WorkingXUm = 2 |
| 136 | assignment | 값을 대상에 대입합니다: WorkingYUm = 3 |
| 136 | assignment | 값을 대상에 대입합니다: CandidateXUm = 70 |
| 136 | assignment | 값을 대상에 대입합니다: CandidateYUm = 80 |
| 136 | local-declaration | 지역 변수를 선언합니다: var reference = fake.Snapshot.Points[11] with { BaseXUm = 4, BaseYUm = 5, WorkingXUm = 2, WorkingYUm = 3, CandidateXUm = 70, CandidateYUm = 80 }; |
| 136 | variable-initializer | 변수의 초기값을 지정합니다: reference = fake.Snapshot.Points[11] with { BaseXUm = 4, BaseYUm = 5, WorkingXUm = 2, WorkingYUm = 3, CandidateXUm = 70, CandidateYUm = 80 } |
| 137 | assignment | 값을 대상에 대입합니다: Version = 12 |
| 137 | assignment | 값을 대상에 대입합니다: CandidateStatus = "DRAFT" |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 12, CandidateStatus = "DRAFT" }) |
| 138 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ReferenceValues", reference) |
| 138 | local-declaration | 지역 변수를 선언합니다: var candidateF = ((double?, double?))Invoke(view, "ReferenceValues", reference)!; |
| 138 | variable-initializer | 변수의 초기값을 지정합니다: candidateF = ((double?, double?))Invoke(view, "ReferenceValues", reference)! |
| 139 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("legacy_reference_fallback_ignores_unresolved_candidate_fields", candidateF == (2.0, 3.0)) |
| 140 | assignment | 값을 대상에 대입합니다: Version = 13 |
| 140 | assignment | 값을 대상에 대입합니다: CandidateStatus = "APPLIED" |
| 140 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 13, CandidateStatus = "APPLIED" }) |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ReferenceValues", reference) |
| 141 | local-declaration | 지역 변수를 선언합니다: var appliedF = ((double?, double?))Invoke(view, "ReferenceValues", reference)!; |
| 141 | variable-initializer | 변수의 초기값을 지정합니다: appliedF = ((double?, double?))Invoke(view, "ReferenceValues", reference)! |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("applied_candidate_not_reused_as_reference_F", appliedF == (2.0, 3.0)) |
| 143 | assignment | 값을 대상에 대입합니다: OriginalXUm = 100 |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select((p, index) => index == 1 ? p with { OriginalXUm = 100 } : p).ToArray() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Snapshot.Points.Select((p, index) => index == 1 ? p with { OriginalXUm = 100 } : p) |
| 143 | conditional-expression | 조건에 따라 결과식을 선택합니다: index == 1 ? p with { OriginalXUm = 100 } : p |
| 143 | local-declaration | 지역 변수를 선언합니다: var originalChange = fake.Snapshot.Points.Select((p, index) => index == 1 ? p with { OriginalXUm = 100 } : p).ToArray(); |
| 143 | variable-initializer | 변수의 초기값을 지정합니다: originalChange = fake.Snapshot.Points.Select((p, index) => index == 1 ? p with { OriginalXUm = 100 } : p).ToArray() |
| 144 | assignment | 값을 대상에 대입합니다: Version = 14 |
| 144 | assignment | 값을 대상에 대입합니다: Points = originalChange |
| 144 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 14, Points = originalChange }) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterOriginal", false) |
| 145 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 145 | local-declaration | 지역 변수를 선언합니다: var workingMean = scatter.Metrics.MeanX; |
| 145 | variable-initializer | 변수의 초기값을 지정합니다: workingMean = scatter.Metrics.MeanX |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterOriginal", true) |
| 146 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 147 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("original_scatter_uses_preserved_values", scatter.Metrics.MeanX > workingMean + 1) |
| 148 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("masked_scatter_exclusion_count", scatter.Metrics.Masked == 1 && scatter.Metrics.Count == 79) |
| 149 | assignment | 값을 대상에 대입합니다: Version = 20 |
| 149 | assignment | 값을 대상에 대입합니다: RunId = "large" |
| 149 | assignment | 값을 대상에 대입합니다: IsSimulation = true |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(Snapshot(10000) with { Version = 20, RunId = "large", IsSimulation = true }) |
| 149 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(10000) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("new_run_resets_final_scatter_reference_selection", MeasurementMapMode(view)=="level" && ((CManualInspectionScatterControl)view.FindName("ScatterPlot")).DataKind=="WORKING" && Field<string>(view, "_scatterScope") ==… |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string>(view, "_scatterScope") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ScatterPlot") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<bool>(view, "_scatterOriginal") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view, "_representativeKey") |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<HashSet<string>>(view, "_selected") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_cell", 0) |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Refresh") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.UpdateLayout() |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-10000-dark.png") |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: watch.Stop() |
| 151 | local-declaration | 지역 변수를 선언합니다: var watch = Stopwatch.StartNew(); |
| 151 | variable-initializer | 변수의 초기값을 지정합니다: watch = Stopwatch.StartNew() |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ten_thousand_points_retained", fake.Snapshot.Points.Count == 10000 && Field<Dictionary<string, CManualInspectionUiPoint>>(view, "_points").Count == 10000) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<Dictionary<string, CManualInspectionUiPoint>>(view, "_points") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ten_thousand_fit_does_not_crop_groups", ((IList)Private(map, "_hits")).Count == 10000, new { hits = ((IList)Private(map, "_hits")).Count }) |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map, "_hits") |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map, "_hits") |
| 154 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("ten_thousand_native_layout_completes", watch.Elapsed.TotalSeconds < 12, new { milliseconds = watch.Elapsed.TotalMilliseconds }) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("sim_mode_has_no_injection_ui", view.FindName("SimulationOptions") is null) |
| 155 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SimulationOptions") |
| 156 | assignment | 값을 대상에 대입합니다: window.Width = 1120 |
| 156 | assignment | 값을 대상에 대입합니다: window.Height = 820 |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.UpdateLayout() |
| 156 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-1120-dark.png") |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("compact_native_layout_finite", double.IsFinite(map.ActualWidth) && map.ActualWidth > 200 && scatter.ActualWidth > 150) |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(map.ActualWidth) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Shutdown() |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("unhandled_ui_failure", false, ex.ToString()) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ex.ToString() |
| 160 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 161 | local-declaration | 지역 변수를 선언합니다: var result = new { schemaVersion = "a3-manual-inspection-native-ui/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Standalone STA WPF view with fake controller and current application theme/styles |
| 161 | variable-initializer | 변수의 초기값을 지정합니다: result = new { schemaVersion = "a3-manual-inspection-native-ui/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Standalone STA WPF view with fake controller and current application theme/styles. No |
| 163 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-results.json"), JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true })) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-results.json") |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true }) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(JsonSerializer.Serialize(new { result.passed, result.tests, result.failures })) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { result.passed, result.tests, result.failures }) |
| 164 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 164 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Main"]
 N0["L37 if"]
 M -->|포함| N0
 N1["L42 if"]
 M -->|포함| N1
 N2["L42 switch-expression"]
 M -->|포함| N2
 N3["L43 try"]
 M -->|포함| N3
 N4["L74 for"]
 N3 -->|포함| N4
 N5["L76 for"]
 N3 -->|포함| N5
 N6["L160 catch"]
 N3 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `IntegrationImpact` · L166–236

[tests/ManualInspection/UiHarness/Program.cs:166–236](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L166-L236)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.IntegrationImpact() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 170 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 171 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 172 | initial.Points.Select((p, i) => i == 1 ? p with { Source = "IMPORTED", IsProxy = false } : p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 172 | initial.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 173 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 174 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 175 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 176 | new Window | unresolved | None |
| 177 | window.Show | unresolved | None |
| 177 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 177 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 178 | ((TextBlock)view.FindName("StagePositionText")).Text.Contains | unresolved | None |
| 178 | view.FindName | unresolved | None |
| 179 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 179 | ((TextBlock)view.FindName("StagePositionText")).Text.Contains | unresolved | None |
| 179 | view.FindName | unresolved | None |
| 179 | ((TextBlock)view.FindName("StagePositionText")).Text.Contains | unresolved | None |
| 179 | view.FindName | unresolved | None |
| 180 | view.FindName | unresolved | None |
| 181 | filter.Items.Cast<object>().SingleOrDefault | unresolved | None |
| 181 | filter.Items.Cast<object> | unresolved | None |
| 181 | x.GetType().GetProperty("Value")!.GetValue | candidate | OverloadResolutionFailure |
| 181 | x.GetType().GetProperty | unresolved | None |
| 181 | x.GetType | unresolved | None |
| 182 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 183 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 184 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered").Select(p => p.Key).SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 184 | Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered").Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 184 | Field<IReadOnlyList<CManualInspectionUiPoint>> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 185 | points[1].SourceText.Contains | resolved | bool string.Contains(string) |
| 186 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 186 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view, points[1] with { HasAppliedOffset = false }, "applied", fake.Snapshot)).Color.ToString | unresolved | None |
| 186 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |
| 187 | view.FindName | unresolved | None |
| 188 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 188 | legend.Children.OfType<StackPanel>().SelectMany(p => p.Children.OfType<TextBlock>()).Any | unresolved | None |
| 188 | legend.Children.OfType<StackPanel>().SelectMany | unresolved | None |
| 188 | legend.Children.OfType<StackPanel> | unresolved | None |
| 188 | p.Children.OfType<TextBlock> | unresolved | None |
| 188 | t.Text.Contains | unresolved | None |
| 188 | t.Text.Contains | unresolved | None |
| 189 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 190 | view.FindName | unresolved | None |
| 192 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 192 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 193 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 193 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 194 | map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")).RaiseEvent | unresolved | None |
| 194 | map.ContextMenu!.Items.OfType<MenuItem>().Single | unresolved | None |
| 194 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 194 | i.Header.ToString()!.Contains | unresolved | None |
| 194 | i.Header.ToString | unresolved | None |
| 194 | new RoutedEventArgs | unresolved | None |
| 194 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 195 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 196 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 197 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 197 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 198 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 198 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 199 | Test | candidate | OverloadResolutionFailure |
| 199 | map.ContextMenu!.Items.OfType<MenuItem>().Single | unresolved | None |
| 199 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 199 | i.Header.ToString()!.Contains | unresolved | None |
| 199 | i.Header.ToString | unresolved | None |
| 200 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 200 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 202 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 203 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 204 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 205 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 206 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 207 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 208 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 210 | points.Select((p, i) => i == 3 ? p with { IsMasked = true } : p).Append(extraBeam).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 210 | points.Select((p, i) => i == 3 ? p with { IsMasked = true } : p).Append | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Append<Drilling.UI.Views.CManualInspectionUiPoint>(Drilling.UI.Views.CManualInspectionUiPoint) |
| 210 | points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 211 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 212 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 213 | flying.All | resolved | bool System.Collections.Generic.IEnumerable<string>.All<string>(System.Func<string, bool>) |
| 213 | mixed.Single | resolved | Drilling.UI.Views.CManualInspectionUiPoint System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Single<Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, bool>) |
| 214 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 214 | flying.Contains | resolved | bool System.ReadOnlySpan<string>.Contains<string>(string) |
| 215 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 215 | CManualInspectionView.ValidatedLevelNames([" A ", "B", "C", "D"]).SequenceEqual | resolved | bool System.ReadOnlySpan<string>.SequenceEqual<string>(System.ReadOnlySpan<string>) |
| 215 | CManualInspectionView.ValidatedLevelNames | resolved | string[] Drilling.UI.Views.CManualInspectionView.ValidatedLevelNames(System.Collections.Generic.IEnumerable<string>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1247 |
| 216 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 216 | Rejects | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 216 | CManualInspectionView.ValidatedLevelNames | resolved | string[] Drilling.UI.Views.CManualInspectionView.ValidatedLevelNames(System.Collections.Generic.IEnumerable<string>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1247 |
| 217 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 217 | Rejects | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 217 | CManualInspectionView.ValidatedLevelNames | resolved | string[] Drilling.UI.Views.CManualInspectionView.ValidatedLevelNames(System.Collections.Generic.IEnumerable<string>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1247 |
| 217 | new string | resolved | string.String(char, int) |
| 218 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 218 | Rejects | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 218 | CManualInspectionView.ValidatedLevelNames | resolved | string[] Drilling.UI.Views.CManualInspectionView.ValidatedLevelNames(System.Collections.Generic.IEnumerable<string>) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1247 |
| 219 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 219 | fake.Calls.All | resolved | bool System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.All<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>(System.Func<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request), bool>) |
| 220 | Invoke | candidate | OverloadResolutionFailure |
| 220 | new RoutedEventArgs | unresolved | None |
| 221 | view.FindName | unresolved | None |
| 222 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 222 | files.Items.OfType<MenuItem>().All | unresolved | None |
| 222 | files.Items.OfType<MenuItem> | unresolved | None |
| 222 | item.Header.ToString()!.Contains | unresolved | None |
| 222 | item.Header.ToString | unresolved | None |
| 224 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 225 | Invoke | candidate | OverloadResolutionFailure |
| 225 | new RoutedEventArgs | unresolved | None |
| 225 | view.FindName | unresolved | None |
| 226 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | files.Items.OfType<MenuItem>().All | unresolved | None |
| 226 | files.Items.OfType<MenuItem> | unresolved | None |
| 226 | item.Header.ToString()!.Contains | unresolved | None |
| 226 | item.Header.ToString | unresolved | None |
| 228 | Render | candidate | OverloadResolutionFailure |
| 229 | window.Close | unresolved | None |
| 229 | _application.Shutdown | unresolved | None |
| 231 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 231 | ex.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 234 | File.WriteAllText | unresolved | None |
| 234 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 234 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>>(<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>, System.Text.Json.JsonSerializerOptions?) |
| 234 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 235 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 235 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures>>(<anonymous type: bool passed,  tests, int failures>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 168 | try | 예외 처리 범위입니다: try |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(80) |
| 171 | local-declaration | 지역 변수를 선언합니다: var initial = Snapshot(80); |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: initial = Snapshot(80) |
| 172 | assignment | 값을 대상에 대입합니다: Source = "IMPORTED" |
| 172 | assignment | 값을 대상에 대입합니다: IsProxy = false |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Select((p, i) => i == 1 ? p with { Source = "IMPORTED", IsProxy = false } : p).ToArray() |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Select((p, i) => i == 1 ? p with { Source = "IMPORTED", IsProxy = false } : p) |
| 172 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 1 ? p with { Source = "IMPORTED", IsProxy = false } : p |
| 172 | local-declaration | 지역 변수를 선언합니다: var points = initial.Points.Select((p, i) => i == 1 ? p with { Source = "IMPORTED", IsProxy = false } : p).ToArray(); |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: points = initial.Points.Select((p, i) => i == 1 ? p with { Source = "IMPORTED", IsProxy = false } : p).ToArray() |
| 173 | assignment | 값을 대상에 대입합니다: Version = 41 |
| 173 | assignment | 값을 대상에 대입합니다: Points = points |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(initial with { Version = 41, Points = points }) |
| 173 | local-declaration | 지역 변수를 선언합니다: var fake = new FakeController(initial with { Version = 41, Points = points }); |
| 173 | variable-initializer | 변수의 초기값을 지정합니다: fake = new FakeController(initial with { Version = 41, Points = points }) |
| 174 | assignment | 값을 대상에 대입합니다: DataContext = fake |
| 174 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting = (_,_,_) => true |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_,_,_) => true } |
| 174 | local-declaration | 지역 변수를 선언합니다: var view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_,_,_) => true }; |
| 174 | variable-initializer | 변수의 초기값을 지정합니다: view = new CManualInspectionView { DataContext = fake, ConfirmationForTesting = (_,_,_) => true } |
| 175 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 176 | assignment | 값을 대상에 대입합니다: Width = 1490 |
| 176 | assignment | 값을 대상에 대입합니다: Height = 900 |
| 176 | assignment | 값을 대상에 대입합니다: Content = view |
| 176 | assignment | 값을 대상에 대입합니다: Left = -20000 |
| 176 | assignment | 값을 대상에 대입합니다: Top = -20000 |
| 176 | assignment | 값을 대상에 대입합니다: ShowInTaskbar = false |
| 176 | assignment | 값을 대상에 대입합니다: ShowActivated = false |
| 176 | assignment | 값을 대상에 대입합니다: WindowStyle = WindowStyle.None |
| 176 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window { Width = 1490, Height = 900, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 176 | local-declaration | 지역 변수를 선언합니다: var window = new Window { Width = 1490, Height = 900, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None }; |
| 176 | variable-initializer | 변수의 초기값을 지정합니다: window = new Window { Width = 1490, Height = 900, Content = view, Left = -20000, Top = -20000, ShowInTaskbar = false, ShowActivated = false, WindowStyle = WindowStyle.None } |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 177 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("arrival_label_not_live_motor_feedback", ((TextBlock)view.FindName("StagePositionText")).Text.Contains("확인한 위치")) |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("StagePositionText")).Text.Contains("확인한 위치") |
| 178 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StagePositionText") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("unknown_arrival_shown_as_dash", ((TextBlock)view.FindName("StagePositionText")).Text.Contains("—") && !((TextBlock)view.FindName("StagePositionText")).Text.Contains("NaN")) |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("StagePositionText")).Text.Contains("—") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StagePositionText") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("StagePositionText")).Text.Contains("NaN") |
| 179 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StagePositionText") |
| 180 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("SourceFilter") |
| 180 | local-declaration | 지역 변수를 선언합니다: var filter = (ComboBox)view.FindName("SourceFilter"); |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: filter = (ComboBox)view.FindName("SourceFilter") |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: filter.Items.Cast<object>().SingleOrDefault(x => (string?)x.GetType().GetProperty("Value")!.GetValue(x) == "IMPORTED") |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: filter.Items.Cast<object>() |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.GetType().GetProperty("Value")!.GetValue(x) |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.GetType().GetProperty("Value") |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.GetType() |
| 181 | local-declaration | 지역 변수를 선언합니다: var importedChoice = filter.Items.Cast<object>().SingleOrDefault(x => (string?)x.GetType().GetProperty("Value")!.GetValue(x) == "IMPORTED"); |
| 181 | variable-initializer | 변수의 초기값을 지정합니다: importedChoice = filter.Items.Cast<object>().SingleOrDefault(x => (string?)x.GetType().GetProperty("Value")!.GetValue(x) == "IMPORTED") |
| 182 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("imported_filter_choice_present", importedChoice is not null) |
| 183 | assignment | 값을 대상에 대입합니다: filter.SelectedItem = importedChoice |
| 183 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("imported_filter_exact_source", Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered").Select(p => p.Key).SequenceEqual([points[1].Key])) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered").Select(p => p.Key).SequenceEqual([points[1].Key]) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered").Select(p => p.Key) |
| 184 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<IReadOnlyList<CManualInspectionUiPoint>>(view, "_filtered") |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("imported_reference_marker_keeps_imported_source_label", points[1].CanBeReference && points[1].Source=="IMPORTED"&&points[1].SourceText.Contains("불러온")) |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points[1].SourceText.Contains("불러온") |
| 186 | assignment | 값을 대상에 대입합니다: HasAppliedOffset = false |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("imported_result_does_not_invent_active_offset", ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view, points[1] with { HasAppliedOffset = false }, "applied", fake.Snapshot)).Color.ToString() == "#FFDBE4EA") |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view, points[1] with { HasAppliedOffset = false }, "applied", fake.Snapshot)).Color.ToString() |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view, points[1] with { HasAppliedOffset = false }, "applied", fake.Snapshot) |
| 187 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MapLegendItems") |
| 187 | local-declaration | 지역 변수를 선언합니다: var legend = (WrapPanel)view.FindName("MapLegendItems"); |
| 187 | variable-initializer | 변수의 초기값을 지정합니다: legend = (WrapPanel)view.FindName("MapLegendItems") |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_legend_marks_unmeasured_and_initialized", legend.Children.OfType<StackPanel>().SelectMany(p => p.Children.OfType<TextBlock>()).Any(t => t.Text.Contains("유효 측정 없음")&#124;&#124;t.Text.Contains("초기화"))) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legend.Children.OfType<StackPanel>().SelectMany(p => p.Children.OfType<TextBlock>()).Any(t => t.Text.Contains("유효 측정 없음")&#124;&#124;t.Text.Contains("초기화")) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legend.Children.OfType<StackPanel>().SelectMany(p => p.Children.OfType<TextBlock>()) |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: legend.Children.OfType<StackPanel>() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: p.Children.OfType<TextBlock>() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: t.Text.Contains("유효 측정 없음") |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: t.Text.Contains("초기화") |
| 189 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("imported_table_preserves_original", points[1].OriginalJudge == "OK" && points[1].OriginalXUm == initial.Points[1].OriginalXUm) |
| 190 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 190 | local-declaration | 지역 변수를 선언합니다: var map = (CManualInspectionMapControl)view.FindName("PositionMap"); |
| 190 | variable-initializer | 변수의 초기값을 지정합니다: map = (CManualInspectionMapControl)view.FindName("PositionMap") |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ChangeSelection", new CManualInspectionSelectionEventArgs([points[1].Key], points[1].Key)) |
| 192 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([points[1].Key], points[1].Key) |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 193 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")).RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("상세") |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("raw_history_uses_controller_full_history", fake.Calls.Count == 1 && fake.Calls[0].Action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint && fake.Calls[0].Request.FocusKey == points[1].Key) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("raw_history_request_current_version", fake.Calls[0].Request.ExpectedVersion == 41) |
| 197 | assignment | 값을 대상에 대입합니다: Version = 42 |
| 197 | assignment | 값을 대상에 대입합니다: IsBusy = true |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 42, IsBusy = true }) |
| 197 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 198 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 199 | assignment | 값을 대상에 대입합니다: map.ContextMenu.IsOpen = false |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("busy_history_disabled_consistent_with_serial_controller", !map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")).IsEnabled) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i => i.Header.ToString()!.Contains("상세")) |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString()!.Contains("상세") |
| 199 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 200 | assignment | 값을 대상에 대입합니다: Version = 43 |
| 200 | assignment | 값을 대상에 대입합니다: IsBusy = false |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 43, IsBusy = false }) |
| 200 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 201 | assignment | 값을 대상에 대입합니다: BaseXUm = 13 |
| 201 | assignment | 값을 대상에 대입합니다: BaseYUm = 4 |
| 201 | assignment | 값을 대상에 대입합니다: WorkingXUm = 3 |
| 201 | assignment | 값을 대상에 대입합니다: WorkingYUm = 2 |
| 201 | assignment | 값을 대상에 대입합니다: CandidateXUm = 70 |
| 201 | assignment | 값을 대상에 대입합니다: CandidateYUm = 80 |
| 201 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm = 13 |
| 201 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm = 4 |
| 201 | local-declaration | 지역 변수를 선언합니다: var reference = points[2] with { BaseXUm = 13, BaseYUm = 4, WorkingXUm = 3, WorkingYUm = 2, CandidateXUm = 70, CandidateYUm = 80, ReferenceFinalXUm = 13, ReferenceFinalYUm = 4 }; |
| 201 | variable-initializer | 변수의 초기값을 지정합니다: reference = points[2] with { BaseXUm = 13, BaseYUm = 4, WorkingXUm = 3, WorkingYUm = 2, CandidateXUm = 70, CandidateYUm = 80, ReferenceFinalXUm = 13, ReferenceFinalYUm = 4 } |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ReferenceValues", reference) |
| 202 | local-declaration | 지역 변수를 선언합니다: var resolved = ((double?, double?))Invoke(view, "ReferenceValues", reference)!; |
| 202 | variable-initializer | 변수의 초기값을 지정합니다: resolved = ((double?, double?))Invoke(view, "ReferenceValues", reference)! |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("consumed_raw_uses_engine_resolved_F", resolved == (13.0, 4.0)) |
| 204 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm = null |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ReferenceValues", reference with { ReferenceFinalYUm = null }) |
| 204 | local-declaration | 지역 변수를 선언합니다: var partial = ((double?, double?))Invoke(view, "ReferenceValues", reference with { ReferenceFinalYUm = null })!; |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: partial = ((double?, double?))Invoke(view, "ReferenceValues", reference with { ReferenceFinalYUm = null })! |
| 205 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("partial_resolved_F_does_not_guess_other_axis", partial == (null, null)) |
| 206 | assignment | 값을 대상에 대입합니다: Version = 44 |
| 206 | assignment | 값을 대상에 대입합니다: CandidateStatus = "Applied" |
| 206 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 44, CandidateStatus = "Applied" }) |
| 207 | assignment | 값을 대상에 대입합니다: ReferenceFinalXUm = null |
| 207 | assignment | 값을 대상에 대입합니다: ReferenceFinalYUm = null |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ReferenceValues", reference with { ReferenceFinalXUm = null, ReferenceFinalYUm = null }) |
| 207 | local-declaration | 지역 변수를 선언합니다: var legacy = ((double?, double?))Invoke(view, "ReferenceValues", reference with { ReferenceFinalXUm = null, ReferenceFinalYUm = null })!; |
| 207 | variable-initializer | 변수의 초기값을 지정합니다: legacy = ((double?, double?))Invoke(view, "ReferenceValues", reference with { ReferenceFinalXUm = null, ReferenceFinalYUm = null })! |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("candidate_status_case_insensitive", legacy == (3.0, 2.0)) |
| 209 | assignment | 값을 대상에 대입합니다: Key = "IMPORTED-B12" |
| 209 | assignment | 값을 대상에 대입합니다: BeamNo = 12 |
| 209 | local-declaration | 지역 변수를 선언합니다: var extraBeam = points[1] with { Key = "IMPORTED-B12", BeamNo = 12 }; |
| 209 | variable-initializer | 변수의 초기값을 지정합니다: extraBeam = points[1] with { Key = "IMPORTED-B12", BeamNo = 12 } |
| 210 | assignment | 값을 대상에 대입합니다: IsMasked = true |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((p, i) => i == 3 ? p with { IsMasked = true } : p).Append(extraBeam).ToArray() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((p, i) => i == 3 ? p with { IsMasked = true } : p).Append(extraBeam) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: points.Select((p, i) => i == 3 ? p with { IsMasked = true } : p) |
| 210 | conditional-expression | 조건에 따라 결과식을 선택합니다: i == 3 ? p with { IsMasked = true } : p |
| 210 | local-declaration | 지역 변수를 선언합니다: var mixed = points.Select((p, i) => i == 3 ? p with { IsMasked = true } : p).Append(extraBeam).ToArray(); |
| 210 | variable-initializer | 변수의 초기값을 지정합니다: mixed = points.Select((p, i) => i == 3 ? p with { IsMasked = true } : p).Append(extraBeam).ToArray() |
| 211 | assignment | 값을 대상에 대입합니다: Version = 45 |
| 211 | assignment | 값을 대상에 대입합니다: Points = mixed |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 45, Points = mixed }) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "ExpandFlyingKeys", (object)new[] { points[1].Key }) |
| 212 | local-declaration | 지역 변수를 선언합니다: var flying = (string[])Invoke(view, "ExpandFlyingKeys", (object)new[] { points[1].Key })!; |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: flying = (string[])Invoke(view, "ExpandFlyingKeys", (object)new[] { points[1].Key })! |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("flying_keeps_selected_Beam_row", flying.Length == 4 && flying.All(k => mixed.Single(p => p.Key == k).BeamNo == 11)) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: flying.All(k => mixed.Single(p => p.Key == k).BeamNo == 11) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: mixed.Single(p => p.Key == k) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("flying_excludes_masked_in_same_row", !flying.Contains(points[3].Key)) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: flying.Contains(points[3].Key) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("level_names_trimmed", CManualInspectionView.ValidatedLevelNames([" A ", "B", "C", "D"]).SequenceEqual(["A", "B", "C", "D"])) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.ValidatedLevelNames([" A ", "B", "C", "D"]).SequenceEqual(["A", "B", "C", "D"]) |
| 215 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.ValidatedLevelNames([" A ", "B", "C", "D"]) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("duplicate_trimmed_level_names_rejected", Rejects(() => CManualInspectionView.ValidatedLevelNames(["A", " A ", "C", "D"]))) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rejects(() => CManualInspectionView.ValidatedLevelNames(["A", " A ", "C", "D"])) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.ValidatedLevelNames(["A", " A ", "C", "D"]) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("long_level_names_rejected", Rejects(() => CManualInspectionView.ValidatedLevelNames([new string('A', 21), "B", "C", "D"]))) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rejects(() => CManualInspectionView.ValidatedLevelNames([new string('A', 21), "B", "C", "D"])) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.ValidatedLevelNames([new string('A', 21), "B", "C", "D"]) |
| 217 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new string('A', 21) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("blank_level_names_rejected", Rejects(() => CManualInspectionView.ValidatedLevelNames([" ", "B", "C", "D"]))) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Rejects(() => CManualInspectionView.ValidatedLevelNames([" ", "B", "C", "D"])) |
| 218 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.ValidatedLevelNames([" ", "B", "C", "D"]) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("impact_checks_send_no_motion_or_correction", fake.Calls.All(c => c.Action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint)) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.All(c => c.Action == EN_MANUAL_INSPECTION_UI_ACTION.ShowPoint) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Files_Click", view, new RoutedEventArgs()) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 221 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 221 | local-declaration | 지역 변수를 선언합니다: var files = ((Button)view.FindName("FilesButton")).ContextMenu!; |
| 221 | variable-initializer | 변수의 초기값을 지정합니다: files = ((Button)view.FindName("FilesButton")).ContextMenu! |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("real_profile_has_no_SIM_fixture_action", files.Items.OfType<MenuItem>().All(item => !item.Header.ToString()!.Contains("SIM"))) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Items.OfType<MenuItem>().All(item => !item.Header.ToString()!.Contains("SIM")) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Items.OfType<MenuItem>() |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("SIM") |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 223 | assignment | 값을 대상에 대입합니다: files.IsOpen = false |
| 224 | assignment | 값을 대상에 대입합니다: Version = 46 |
| 224 | assignment | 값을 대상에 대입합니다: IsSimulation = true |
| 224 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(fake.Snapshot with { Version = 46, IsSimulation = true }) |
| 225 | assignment | 값을 대상에 대입합니다: files = ((Button)view.FindName("FilesButton")).ContextMenu! |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view, "Files_Click", view, new RoutedEventArgs()) |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 225 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("SIM_profile_has_no_fixture_action", files.Items.OfType<MenuItem>().All(item => !item.Header.ToString()!.Contains("SIM"))) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Items.OfType<MenuItem>().All(item => !item.Header.ToString()!.Contains("SIM")) |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: files.Items.OfType<MenuItem>() |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString()!.Contains("SIM") |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Header.ToString() |
| 227 | assignment | 값을 대상에 대입합니다: files.IsOpen = false |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view, "native-imported-filter-dark.png") |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 229 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Shutdown() |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("integration_impact_unhandled", false, ex.ToString()) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ex.ToString() |
| 231 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 232 | local-declaration | 지역 변수를 선언합니다: var result = new { schemaVersion = "a3-manual-inspection-ui-integration-impact/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Targeted native UI changes only; the prior49 suite is not repeated. I |
| 232 | variable-initializer | 변수의 초기값을 지정합니다: result = new { schemaVersion = "a3-manual-inspection-ui-integration-impact/1", passed = _failures == 0, tests = Checks.Count, failures = _failures, scope = "Targeted native UI changes only; the prior49 suite is not repeated. Impor |
| 234 | assignment | 값을 대상에 대입합니다: WriteIndented = true |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output, "ui-integration-impact-results.json"), JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true })) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, "ui-integration-impact-results.json") |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(result, new JsonSerializerOptions { WriteIndented = true }) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions { WriteIndented = true } |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(JsonSerializer.Serialize(new { result.passed, result.tests, result.failures })) |
| 235 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new { result.passed, result.tests, result.failures }) |
| 235 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures == 0 ? 0 : 1 |
| 235 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures == 0 ? 0 : 1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["IntegrationImpact"]
 N0["L168 try"]
 M -->|포함| N0
 N1["L231 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Rejects` · L237–237

[tests/ManualInspection/UiHarness/Program.cs:237–237](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L237-L237)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Program.Rejects(System.Action) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | bool |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| action | System.Action | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 237 | action | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: action() |
| 237 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException) |
| 237 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 237 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 237 | try | 예외 처리 범위입니다: try |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Rejects"]
 N0["L237 catch"]
 M -->|포함| N0
 N1["L237 try"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SyncLevels` · L238–320

[tests/ManualInspection/UiHarness/Program.cs:238–320](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L238-L320)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Program.SyncLevels() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | int |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 242 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 243 | Snapshot | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 244 | new FakeController | resolved | FakeController.FakeController(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:15 |
| 245 | new List<(string Title,string Description,string Button)> | resolved | System.Collections.Generic.List<(string Title, string Description, string Button)>.List() |
| 247 | new CManualInspectionView | resolved | Drilling.UI.Views.CManualInspectionView.CManualInspectionView() · Drilling.UI/Views/CManualInspectionView.xaml.cs:137 |
| 247 | confirmations.Add | resolved | void System.Collections.Generic.List<(string Title, string Description, string Button)>.Add((string Title, string Description, string Button)) |
| 248 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 249 | new Window | unresolved | None |
| 250 | window.Show | unresolved | None |
| 250 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 250 | SelectMeasurementView | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 251 | view.FindName | unresolved | None |
| 252 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 252 | MeasurementMapMode | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 253 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 253 | view.FindName | unresolved | None |
| 254 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 254 | new[]{"InspectorSection","LeftInspectorSection","ReferenceSection","CorrectionSection","SettingsSection","ScatterSection","ResultsSection"}.All | candidate | OverloadResolutionFailure |
| 254 | view.FindName | unresolved | None |
| 255 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 255 | new[]{"SimulationOptions","SimulationDemoButton","MoveButton","MoveMeasureCorrectButton","SideStopButton","PanToolButton","LoadResultButton"}.All | candidate | OverloadResolutionFailure |
| 255 | view.FindName | unresolved | None |
| 256 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 256 | view.FindName | unresolved | None |
| 256 | .ToString | unresolved | None |
| 256 | .Contains | unresolved | None |
| 257 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 257 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 258 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 258 | ((TextBlock)view.FindName("StatusText")).Text.Contains | unresolved | None |
| 258 | view.FindName | unresolved | None |
| 259 | view.FindName | unresolved | None |
| 259 | .ToString | unresolved | None |
| 259 | .Contains | unresolved | None |
| 263 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 263 | originSamples.Select(p=>Brush(p)).Distinct().Single | resolved | string System.Collections.Generic.IEnumerable<string>.Single<string>() |
| 263 | originSamples.Select(p=>Brush(p)).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>() |
| 263 | originSamples.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, string>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, string>) |
| 263 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 264 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 264 | CManualInspectionDrawing.AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1894 |
| 265 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 265 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 266 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 266 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 267 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 267 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 268 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 268 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 268 | new[]{"OK","UNMEASURED"}.Select(j=>Brush(sample with{WorkingJudge=j})).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 268 | new[]{"OK","UNMEASURED"}.Select(j=>Brush(sample with{WorkingJudge=j})).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>() |
| 268 | new[]{"OK","UNMEASURED"}.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Select<string, string>(System.Func<string, string>) |
| 268 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 269 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 269 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 270 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 270 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 270 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 271 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 271 | new[]{5d,10d,20d,20.001}.Select(x=>Brush(sample with{BaseXUm=x,BaseYUm=0})).Distinct().Count | resolved | int System.Collections.Generic.IEnumerable<string>.Count<string>() |
| 271 | new[]{5d,10d,20d,20.001}.Select(x=>Brush(sample with{BaseXUm=x,BaseYUm=0})).Distinct | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<string>.Distinct<string>() |
| 271 | new[]{5d,10d,20d,20.001}.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<double>.Select<double, string>(System.Func<double, string>) |
| 271 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 272 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 273 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 273 | Brush | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 274 | initial.Points.Select((p,i)=>i==0?p with{DisplayedMeasurementOrigin="FINE · 기타 메뉴",MeasurementSourcePath="synthetic/Fine.csv",HasAppliedOffset=true,AppliedLevel=1,BaseXUm=7}:p).ToArray | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 274 | initial.Points.Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.Select<Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<Drilling.UI.Views.CManualInspectionUiPoint, int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 275 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 275 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 275 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 275 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 276 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 276 | ((TextBlock)view.FindName("PointDetailsText")).Text.Contains | unresolved | None |
| 276 | view.FindName | unresolved | None |
| 276 | ((TextBlock)view.FindName("PointDetailsText")).Text.Contains | unresolved | None |
| 276 | view.FindName | unresolved | None |
| 278 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 278 | ((TextBlock)view.FindName("PointJudgesText")).Text.Contains | unresolved | None |
| 278 | view.FindName | unresolved | None |
| 278 | ((TextBlock)view.FindName("PointErrorText")).Text.Contains | unresolved | None |
| 278 | view.FindName | unresolved | None |
| 278 | view.FindName | unresolved | None |
| 280 | ((Button)view.FindName("LoadRecipeButton")).RaiseEvent | unresolved | None |
| 280 | view.FindName | unresolved | None |
| 280 | new RoutedEventArgs | unresolved | None |
| 280 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 281 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 282 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 282 | CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Refresh,snapshot,0).Contains | resolved | bool string.Contains(string) |
| 282 | CManualInspectionView.DescribeAction | resolved | string Drilling.UI.Views.CManualInspectionView.DescribeAction(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1109 |
| 283 | ((Button)view.FindName("LoadRecipeButton")).RaiseEvent | unresolved | None |
| 283 | view.FindName | unresolved | None |
| 283 | new RoutedEventArgs | unresolved | None |
| 283 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 284 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 284 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 284 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 285 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 285 | new CManualInspectionSelectionEventArgs | resolved | Drilling.UI.Views.CManualInspectionSelectionEventArgs.CManualInspectionSelectionEventArgs(System.Collections.Generic.IReadOnlyList<string>, string?, bool, bool, bool) · Drilling.UI/Views/CManualInspectionMapControl.cs:12 |
| 286 | ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,new[]{key},102L,"P2P")!).GetAwaiter().GetResult | resolved | void System.Runtime.CompilerServices.TaskAwaiter.GetResult() |
| 286 | ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,new[]{key},102L,"P2P")!).GetAwaiter | resolved | System.Runtime.CompilerServices.TaskAwaiter System.Threading.Tasks.Task.GetAwaiter() |
| 286 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 287 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 287 | ((TextBlock)view.FindName("MessageText")).Text.Contains | unresolved | None |
| 287 | view.FindName | unresolved | None |
| 288 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 289 | map.ShowOperationMenu | resolved | void Drilling.UI.Views.CManualInspectionMapControl.ShowOperationMenu() · Drilling.UI/Views/CManualInspectionMapControl.cs:1612 |
| 289 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 289 | map.ContextMenu!.Items.OfType<MenuItem>().Single(i=>i.Header.ToString()=="이동 후 측정").RaiseEvent | unresolved | None |
| 289 | map.ContextMenu!.Items.OfType<MenuItem>().Single | unresolved | None |
| 289 | map.ContextMenu!.Items.OfType<MenuItem> | unresolved | None |
| 289 | i.Header.ToString | unresolved | None |
| 289 | new RoutedEventArgs | unresolved | None |
| 289 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 290 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 290 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 290 | fake.Calls.Last().Request.Keys.SequenceEqual | resolved | bool System.Collections.Generic.IEnumerable<string>.SequenceEqual<string>(System.Collections.Generic.IEnumerable<string>) |
| 290 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 291 | ((Button)view.FindName("StopButton")).RaiseEvent | unresolved | None |
| 291 | view.FindName | unresolved | None |
| 291 | new RoutedEventArgs | unresolved | None |
| 291 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 292 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 293 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 293 | CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Calculate,snapshot,3).Contains | resolved | bool string.Contains(string) |
| 293 | CManualInspectionView.DescribeAction | resolved | string Drilling.UI.Views.CManualInspectionView.DescribeAction(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1109 |
| 294 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 294 | CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining,snapshot with{RemainingCount=3},0).Contains | resolved | bool string.Contains(string) |
| 294 | CManualInspectionView.DescribeAction | resolved | string Drilling.UI.Views.CManualInspectionView.DescribeAction(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION, Drilling.UI.Views.CManualInspectionUiSnapshot, int) · Drilling.UI/Views/CManualInspectionView.xaml.cs:1109 |
| 295 | new CManualInspectionUiResultFile | resolved | Drilling.UI.Views.CManualInspectionUiResultFile.CManualInspectionUiResultFile(string, string, string, System.DateTimeOffset, string) · Drilling.UI/Views/CManualInspectionUiContract.cs:153 |
| 296 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 297 | Invoke | candidate | OverloadResolutionFailure |
| 297 | new RoutedEventArgs | unresolved | None |
| 297 | view.FindName | unresolved | None |
| 298 | menu.Items.OfType<MenuItem>().Single(x=>x.Header.ToString()!.Contains("가져오기")).RaiseEvent | unresolved | None |
| 298 | menu.Items.OfType<MenuItem>().Single | unresolved | None |
| 298 | menu.Items.OfType<MenuItem> | unresolved | None |
| 298 | x.Header.ToString()!.Contains | unresolved | None |
| 298 | x.Header.ToString | unresolved | None |
| 298 | new RoutedEventArgs | unresolved | None |
| 298 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 299 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 299 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 299 | fake.Calls.Last | resolved | (Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request) System.Collections.Generic.IEnumerable<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>.Last<(Drilling.UI.Views.EN_MANUAL_INSPECTION_UI_ACTION Action, Drilling.UI.Views.CManualInspectionUiRequest Request)>() |
| 300 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 300 | confirmations.Last().Title.Contains | resolved | bool string.Contains(string) |
| 300 | confirmations.Last | resolved | (string Title, string Description, string Button) System.Collections.Generic.IEnumerable<(string Title, string Description, string Button)>.Last<(string Title, string Description, string Button)>() |
| 301 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 301 | menu.Items.OfType<MenuItem>().Count | unresolved | None |
| 301 | menu.Items.OfType<MenuItem> | unresolved | None |
| 301 | menu.Items.OfType<MenuItem>().Count | unresolved | None |
| 301 | menu.Items.OfType<MenuItem> | unresolved | None |
| 301 | x.Header.ToString()!.Contains | unresolved | None |
| 301 | x.Header.ToString | unresolved | None |
| 301 | menu.Items.OfType<MenuItem>().Count | unresolved | None |
| 301 | menu.Items.OfType<MenuItem> | unresolved | None |
| 301 | x.Header.ToString()!.Contains | unresolved | None |
| 301 | x.Header.ToString | unresolved | None |
| 301 | x.Header.ToString()!.Contains | unresolved | None |
| 301 | x.Header.ToString | unresolved | None |
| 301 | menu.Items.OfType<MenuItem>().All | unresolved | None |
| 301 | menu.Items.OfType<MenuItem> | unresolved | None |
| 301 | x.Header.ToString()!.Contains | unresolved | None |
| 301 | x.Header.ToString | unresolved | None |
| 301 | x.Header.ToString()!.Contains | unresolved | None |
| 301 | x.Header.ToString | unresolved | None |
| 301 | x.Header.ToString()!.Contains | unresolved | None |
| 301 | x.Header.ToString | unresolved | None |
| 302 | CManualInspectionDrawing.AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1894 |
| 303 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 303 | CManualInspectionDrawing.AppliedLevel | resolved | int Drilling.UI.Views.CManualInspectionDrawing.AppliedLevel(Drilling.UI.Views.CManualInspectionUiPoint, Drilling.UI.Views.CManualInspectionUiSnapshot) · Drilling.UI/Views/CManualInspectionMapControl.cs:1894 |
| 304 | fake.Replace | resolved | void FakeController.Replace(Drilling.UI.Views.CManualInspectionUiSnapshot) · tests/ManualInspection/UiHarness/Program.cs:23 |
| 304 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 304 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 305 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().First | resolved | object System.Collections.Generic.IEnumerable<object>.First<object>() |
| 305 | ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 305 | view.FindName | unresolved | None |
| 306 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 306 | firstRow.GetType().GetProperty("MeasurementLevelText")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 306 | firstRow.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 306 | firstRow.GetType | resolved | System.Type object.GetType() |
| 306 | .ToString | resolved · 동적 구현 선택 가능 | string? object.ToString() |
| 306 | ((TextBlock)view.FindName("PointJudgesText")).Text.Contains | unresolved | None |
| 306 | view.FindName | unresolved | None |
| 307 | Set | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 307 | Invoke | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 308 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 309 | Invoke | candidate | OverloadResolutionFailure |
| 309 | new RoutedEventArgs | unresolved | None |
| 310 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 310 | Field<string?> | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 312 | ((ScrollViewer)view.FindName("WorkspaceScroll")).ScrollToTop | unresolved | None |
| 312 | view.FindName | unresolved | None |
| 312 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 312 | Render | candidate | OverloadResolutionFailure |
| 313 | LoadResources | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 313 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 313 | Render | candidate | OverloadResolutionFailure |
| 314 | view.FindName | unresolved | None |
| 314 | view.FindName | unresolved | None |
| 314 | Pump | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 314 | Render | candidate | OverloadResolutionFailure |
| 315 | window.Close | unresolved | None |
| 315 | _application.Shutdown | unresolved | None |
| 317 | Test | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 317 | e.ToString | resolved · 동적 구현 선택 가능 | string System.Exception.ToString() |
| 319 | File.WriteAllText | unresolved | None |
| 319 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 319 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>>(<anonymous type: string schemaVersion, bool passed,  tests, int failures, string scope, Program.Checks checks>, System.Text.Json.JsonSerializerOptions?) |
| 319 | new JsonSerializerOptions | resolved | System.Text.Json.JsonSerializerOptions.JsonSerializerOptions() |
| 319 | Console.WriteLine | resolved | void System.Console.WriteLine(string?) |
| 319 | JsonSerializer.Serialize | resolved | string System.Text.Json.JsonSerializer.Serialize<<anonymous type: bool passed,  tests, int failures>>(<anonymous type: bool passed,  tests, int failures>, System.Text.Json.JsonSerializerOptions?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 240 | try | 예외 처리 범위입니다: try |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Dark") |
| 243 | assignment | 값을 대상에 대입합니다: Version=100 |
| 243 | assignment | 값을 대상에 대입합니다: SynchronizationText="최근 Rough/Fine 결과를 자동 반영했습니다." |
| 243 | assignment | 값을 대상에 대입합니다: ImportedResultCount=2 |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Snapshot(160) |
| 243 | local-declaration | 지역 변수를 선언합니다: var initial=Snapshot(160) with { Version=100, SynchronizationText="최근 Rough/Fine 결과를 자동 반영했습니다.", ImportedResultCount=2 }; |
| 243 | variable-initializer | 변수의 초기값을 지정합니다: initial=Snapshot(160) with { Version=100, SynchronizationText="최근 Rough/Fine 결과를 자동 반영했습니다.", ImportedResultCount=2 } |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new FakeController(initial) |
| 244 | local-declaration | 지역 변수를 선언합니다: var fake=new FakeController(initial); |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: fake=new FakeController(initial) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new List<(string Title,string Description,string Button)>() |
| 245 | local-declaration | 지역 변수를 선언합니다: var confirmations=new List<(string Title,string Description,string Button)>(); |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: confirmations=new List<(string Title,string Description,string Button)>() |
| 246 | local-declaration | 지역 변수를 선언합니다: var accept=false; |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: accept=false |
| 247 | assignment | 값을 대상에 대입합니다: DataContext=fake |
| 247 | assignment | 값을 대상에 대입합니다: ConfirmationForTesting=(title,description,button)=>{confirmations.Add((title,description,button));return accept;} |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(title,description,button)=>{confirmations.Add((title,description,button));return accept;}} |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations.Add((title,description,button)) |
| 247 | local-declaration | 지역 변수를 선언합니다: var view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(title,description,button)=>{confirmations.Add((title,description,button));return accept;}}; |
| 247 | return | 호출자에게 값 또는 제어를 반환합니다: return accept; |
| 247 | variable-initializer | 변수의 초기값을 지정합니다: view=new CManualInspectionView{DataContext=fake,ConfirmationForTesting=(title,description,button)=>{confirmations.Add((title,description,button));return accept;}} |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view, "_scatterScope", "CELL") |
| 249 | assignment | 값을 대상에 대입합니다: Width=1490 |
| 249 | assignment | 값을 대상에 대입합니다: Height=1060 |
| 249 | assignment | 값을 대상에 대입합니다: Content=view |
| 249 | assignment | 값을 대상에 대입합니다: Left=-20000 |
| 249 | assignment | 값을 대상에 대입합니다: Top=-20000 |
| 249 | assignment | 값을 대상에 대입합니다: ShowInTaskbar=false |
| 249 | assignment | 값을 대상에 대입합니다: ShowActivated=false |
| 249 | assignment | 값을 대상에 대입합니다: WindowStyle=WindowStyle.None |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Window{Width=1490,Height=1060,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 249 | local-declaration | 지역 변수를 선언합니다: var window=new Window{Width=1490,Height=1060,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None}; |
| 249 | variable-initializer | 변수의 초기값을 지정합니다: window=new Window{Width=1490,Height=1060,Content=view,Left=-20000,Top=-20000,ShowInTaskbar=false,ShowActivated=false,WindowStyle=WindowStyle.None} |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SelectMeasurementView(view) |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PositionMap") |
| 251 | local-declaration | 지역 변수를 선언합니다: var map=(CManualInspectionMapControl)view.FindName("PositionMap"); |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: map=(CManualInspectionMapControl)view.FindName("PositionMap") |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("explicit_measurement_view_is_deviation_level",MeasurementMapMode(view)=="level") |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: MeasurementMapMode(view) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_color_is_fixed_without_color_combo",view.FindName("ColorFilter") is null) |
| 253 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ColorFilter") |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("advanced_sections_initially_closed",new[]{"InspectorSection","LeftInspectorSection","ReferenceSection","CorrectionSection","SettingsSection","ScatterSection","ResultsSection"}.All(n=>!((Expander)view.FindName(n)).I… |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"InspectorSection","LeftInspectorSection","ReferenceSection","CorrectionSection","SettingsSection","ScatterSection","ResultsSection"}.All(n=>!((Expander)view.FindName(n)).IsExpanded) |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(n) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("simulation_and_duplicate_motion_controls_removed",new[]{"SimulationOptions","SimulationDemoButton","MoveButton","MoveMeasureCorrectButton","SideStopButton","PanToolButton","LoadResultButton"}.All(n=>view.FindName(n… |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"SimulationOptions","SimulationDemoButton","MoveButton","MoveMeasureCorrectButton","SideStopButton","PanToolButton","LoadResultButton"}.All(n=>view.FindName(n)is null) |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName(n) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("automatic_synchronization_description_reachable",((TextBlock)view.FindName("StatusText")).ToolTip?.ToString()?.Contains(initial.SynchronizationText)==true) |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StatusText") |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains(initial.SynchronizationText) |
| 257 | assignment | 값을 대상에 대입합니다: Version=101 |
| 257 | assignment | 값을 대상에 대입합니다: SyncPending=true |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(initial with{Version=101,SyncPending=true}) |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("StatusText")).Text.Contains("동기화 대기") |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StatusText") |
| 258 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("deferred_synchronization_is_explicit",((TextBlock)view.FindName("StatusText")).Text.Contains("동기화 대기") &&((TextBlock)view.FindName("StatusText")).ToolTip?.ToString()?.Contains("새 결과 대기")==true) |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StatusText") |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 259 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Contains("새 결과 대기") |
| 260 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 260 | assignment | 값을 대상에 대입합니다: BaseXUm=7 |
| 260 | assignment | 값을 대상에 대입합니다: BaseYUm=-2 |
| 260 | assignment | 값을 대상에 대입합니다: WorkingJudge="UNMEASURED" |
| 260 | assignment | 값을 대상에 대입합니다: WorkingXUm=null |
| 260 | assignment | 값을 대상에 대입합니다: WorkingYUm=null |
| 260 | local-declaration | 지역 변수를 선언합니다: var sample=initial.Points[2] with{HasAppliedOffset=true,BaseXUm=7,BaseYUm=-2,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null}; |
| 260 | variable-initializer | 변수의 초기값을 지정합니다: sample=initial.Points[2] with{HasAppliedOffset=true,BaseXUm=7,BaseYUm=-2,WorkingJudge="UNMEASURED",WorkingXUm=null,WorkingYUm=null} |
| 262 | assignment | 값을 대상에 대입합니다: CellNo=1 |
| 262 | assignment | 값을 대상에 대입합니다: HeadNo=1 |
| 262 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin="ROUGH" |
| 262 | assignment | 값을 대상에 대입합니다: CellNo=2 |
| 262 | assignment | 값을 대상에 대입합니다: HeadNo=8 |
| 262 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin="FINE" |
| 262 | assignment | 값을 대상에 대입합니다: CellNo=3 |
| 262 | assignment | 값을 대상에 대입합니다: HeadNo=4 |
| 262 | assignment | 값을 대상에 대입합니다: IsProxy=true |
| 262 | assignment | 값을 대상에 대입합니다: Source="MANUAL" |
| 262 | local-declaration | 지역 변수를 선언합니다: var originSamples=new[]{sample with{CellNo=1,HeadNo=1,DisplayedMeasurementOrigin="ROUGH"},sample with{CellNo=2,HeadNo=8,DisplayedMeasurementOrigin="FINE"},sample with{CellNo=3,HeadNo=4,IsProxy=true,Source="MANUAL"}}; |
| 262 | variable-initializer | 변수의 초기값을 지정합니다: originSamples=new[]{sample with{CellNo=1,HeadNo=1,DisplayedMeasurementOrigin="ROUGH"},sample with{CellNo=2,HeadNo=8,DisplayedMeasurementOrigin="FINE"},sample with{CellNo=3,HeadNo=4,IsProxy=true,Source="MANUAL"}} |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("same_applied_level_across_cells_heads_and_sources",originSamples.Select(p=>Brush(p)).Distinct().Single()=="#FFB88B2A") |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originSamples.Select(p=>Brush(p)).Distinct().Single() |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originSamples.Select(p=>Brush(p)).Distinct() |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: originSamples.Select(p=>Brush(p)) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(p) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("unmeasured_but_applied_point_has_level",CManualInspectionDrawing.AppliedLevel(sample,initial)==1) |
| 264 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.AppliedLevel(sample,initial) |
| 265 | assignment | 값을 대상에 대입합니다: BaseXUm=0 |
| 265 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("applied_zero_is_level_one",Brush(sample with{BaseXUm=0,BaseYUm=0})=="#FF2E9076") |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{BaseXUm=0,BaseYUm=0}) |
| 266 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=false |
| 266 | assignment | 값을 대상에 대입합니다: BaseXUm=0 |
| 266 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("missing_offset_is_gray_not_false_zero",Brush(sample with{HasAppliedOffset=false,BaseXUm=0,BaseYUm=0})=="#FFDBE4EA") |
| 266 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{HasAppliedOffset=false,BaseXUm=0,BaseYUm=0}) |
| 267 | assignment | 값을 대상에 대입합니다: BaseXUm=1 |
| 267 | assignment | 값을 대상에 대입합니다: CandidateXUm=99 |
| 267 | assignment | 값을 대상에 대입합니다: CandidateYUm=99 |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("draft_final_never_colors_active_map",Brush(sample with{BaseXUm=1,CandidateXUm=99,CandidateYUm=99})=="#FF2E9076") |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{BaseXUm=1,CandidateXUm=99,CandidateYUm=99}) |
| 268 | assignment | 값을 대상에 대입합니다: WorkingJudge="NG" |
| 268 | assignment | 값을 대상에 대입합니다: WorkingJudge=j |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("active_level_keeps_ng_red_before_applying_level_palette",Brush(sample with{WorkingJudge="NG"})=="#FFD16776"&&new[]{"OK","UNMEASURED"}.Select(j=>Brush(sample with{WorkingJudge=j})).Distinct().Count()==1) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{WorkingJudge="NG"}) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"OK","UNMEASURED"}.Select(j=>Brush(sample with{WorkingJudge=j})).Distinct().Count() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"OK","UNMEASURED"}.Select(j=>Brush(sample with{WorkingJudge=j})).Distinct() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{"OK","UNMEASURED"}.Select(j=>Brush(sample with{WorkingJudge=j})) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{WorkingJudge=j}) |
| 269 | assignment | 값을 대상에 대입합니다: WorkingJudge="ERROR" |
| 269 | assignment | 값을 대상에 대입합니다: WorkingXUm=1 |
| 269 | assignment | 값을 대상에 대입합니다: WorkingYUm=1 |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_error_remains_distinct_from_successful_history",Brush(sample with{WorkingJudge="ERROR",WorkingXUm=1,WorkingYUm=1},"level")=="#FFD39A45") |
| 269 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{WorkingJudge="ERROR",WorkingXUm=1,WorkingYUm=1},"level") |
| 270 | assignment | 값을 대상에 대입합니다: WorkingJudge="OK" |
| 270 | assignment | 값을 대상에 대입합니다: WorkingXUm=5 |
| 270 | assignment | 값을 대상에 대입합니다: WorkingYUm=0 |
| 270 | assignment | 값을 대상에 대입합니다: BaseXUm=5 |
| 270 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("measurement_and_applied_share_inclusive_bounds",Brush(sample with{WorkingJudge="OK",WorkingXUm=5,WorkingYUm=0},"level")==Brush(sample with{BaseXUm=5,BaseYUm=0})) |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{WorkingJudge="OK",WorkingXUm=5,WorkingYUm=0},"level") |
| 270 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{BaseXUm=5,BaseYUm=0}) |
| 271 | assignment | 값을 대상에 대입합니다: BaseXUm=x |
| 271 | assignment | 값을 대상에 대입합니다: BaseYUm=0 |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("level_upper_ranges_distinct",new[]{5d,10d,20d,20.001}.Select(x=>Brush(sample with{BaseXUm=x,BaseYUm=0})).Distinct().Count()==4) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{5d,10d,20d,20.001}.Select(x=>Brush(sample with{BaseXUm=x,BaseYUm=0})).Distinct().Count() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{5d,10d,20d,20.001}.Select(x=>Brush(sample with{BaseXUm=x,BaseYUm=0})).Distinct() |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new[]{5d,10d,20d,20.001}.Select(x=>Brush(sample with{BaseXUm=x,BaseYUm=0})) |
| 271 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{BaseXUm=x,BaseYUm=0}) |
| 272 | assignment | 값을 대상에 대입합니다: BaseXUm=4 |
| 272 | assignment | 값을 대상에 대입합니다: BaseYUm=4 |
| 272 | assignment | 값을 대상에 대입합니다: LevelMetric="RADIAL" |
| 272 | assignment | 값을 대상에 대입합니다: BaseXUm=4 |
| 272 | assignment | 값을 대상에 대입합니다: BaseYUm=4 |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("radial_metric_uses_common_policy",Brush(sample with{BaseXUm=4,BaseYUm=4},snapshot:initial with{LevelMetric="RADIAL"})=="#FFB88B2A"&&Brush(sample with{BaseXUm=4,BaseYUm=4})=="#FF2E9076") |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{BaseXUm=4,BaseYUm=4},snapshot:initial with{LevelMetric="RADIAL"}) |
| 272 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample with{BaseXUm=4,BaseYUm=4}) |
| 273 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[5,5,20] |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("invalid_level_policy_fails_to_gray",Brush(sample,snapshot:initial with{LevelBoundsUm=[5,5,20]})=="#FFDBE4EA") |
| 273 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Brush(sample,snapshot:initial with{LevelBoundsUm=[5,5,20]}) |
| 274 | assignment | 값을 대상에 대입합니다: Version=102 |
| 274 | assignment | 값을 대상에 대입합니다: Points=initial.Points.Select((p,i)=>i==0?p with{DisplayedMeasurementOrigin="FINE · 기타 메뉴",MeasurementSourcePath="synthetic/Fine.csv",HasAppliedOffset=true,AppliedLevel=1,BaseXUm=7}:p).ToArray() |
| 274 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin="FINE · 기타 메뉴" |
| 274 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath="synthetic/Fine.csv" |
| 274 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=true |
| 274 | assignment | 값을 대상에 대입합니다: AppliedLevel=1 |
| 274 | assignment | 값을 대상에 대입합니다: BaseXUm=7 |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Select((p,i)=>i==0?p with{DisplayedMeasurementOrigin="FINE · 기타 메뉴",MeasurementSourcePath="synthetic/Fine.csv",HasAppliedOffset=true,AppliedLevel=1,BaseXUm=7}:p).ToArray() |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: initial.Points.Select((p,i)=>i==0?p with{DisplayedMeasurementOrigin="FINE · 기타 메뉴",MeasurementSourcePath="synthetic/Fine.csv",HasAppliedOffset=true,AppliedLevel=1,BaseXUm=7}:p) |
| 274 | conditional-expression | 조건에 따라 결과식을 선택합니다: i==0?p with{DisplayedMeasurementOrigin="FINE · 기타 메뉴",MeasurementSourcePath="synthetic/Fine.csv",HasAppliedOffset=true,AppliedLevel=1,BaseXUm=7}:p |
| 274 | local-declaration | 지역 변수를 선언합니다: var snapshot=initial with{Version=102,Points=initial.Points.Select((p,i)=>i==0?p with{DisplayedMeasurementOrigin="FINE · 기타 메뉴",MeasurementSourcePath="synthetic/Fine.csv",HasAppliedOffset=true,AppliedLevel=1,BaseXUm=7}:p).ToArray( |
| 274 | variable-initializer | 변수의 초기값을 지정합니다: snapshot=initial with{Version=102,Points=initial.Points.Select((p,i)=>i==0?p with{DisplayedMeasurementOrigin="FINE · 기타 메뉴",MeasurementSourcePath="synthetic/Fine.csv",HasAppliedOffset=true,AppliedLevel=1,BaseXUm=7}:p).ToArray()} |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(snapshot) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_focusKey",snapshot.Points[0].Key) |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("point_details_show_external_measurement_origin",((TextBlock)view.FindName("PointDetailsText")).Text.Contains("FINE · 기타 메뉴")&&((TextBlock)view.FindName("PointDetailsText")).Text.Contains("synthetic/Fine.csv")) |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointDetailsText")).Text.Contains("FINE · 기타 메뉴") |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointDetailsText") |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointDetailsText")).Text.Contains("synthetic/Fine.csv") |
| 276 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointDetailsText") |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("point_details_prioritize_measurement_deviation_and_judge",((TextBlock)view.FindName("PointJudgesText")).Text.Contains("NG")&&((TextBlock)view.FindName("PointErrorText")).Text.Contains(snapshot.Points[0].Measurement… |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointJudgesText")).Text.Contains("NG") |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointJudgesText") |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointErrorText")).Text.Contains(snapshot.Points[0].MeasurementErrorText) |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointErrorText") |
| 278 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointAppliedText") |
| 279 | local-declaration | 지역 변수를 선언합니다: var before=fake.Calls.Count; |
| 279 | variable-initializer | 변수의 초기값을 지정합니다: before=fake.Calls.Count |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("LoadRecipeButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LoadRecipeButton") |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 280 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 281 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("refresh_dispatches_immediately_without_confirmation",fake.Calls.Count==before+1&&confirmations.Count==0) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("refresh_description_still_explains_no_machine_effect",CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Refresh,snapshot,0).Contains("이동하지")) |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Refresh,snapshot,0).Contains("이동하지") |
| 282 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Refresh,snapshot,0) |
| 283 | assignment | 값을 대상에 대입합니다: accept=true |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("LoadRecipeButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("LoadRecipeButton") |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 283 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("refresh_immediate_keeps_expected_version",fake.Calls.Count==before+2&&fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.Refresh&&fake.Calls.Last().Request.ExpectedVersion==102) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 285 | assignment | 값을 대상에 대입합니다: accept=false |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ChangeSelection",new CManualInspectionSelectionEventArgs([key],key)) |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionSelectionEventArgs([key],key) |
| 285 | local-declaration | 지역 변수를 선언합니다: var key=snapshot.Points[1].Key; |
| 285 | variable-initializer | 변수의 초기값을 지정합니다: key=snapshot.Points[1].Key |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,new[]{key},102L,"P2P")!).GetAwaiter().GetResult() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Task)Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,new[]{key},102L,"P2P")!).GetAwaiter() |
| 286 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"ConfirmOperation",EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasureCorrect,new[]{key},102L,"P2P") |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("removed_measurement_correction_explains_separate_bulk_without_dialog",confirmations.Count==0&&((TextBlock)view.FindName("MessageText")).Text.Contains("일괄")) |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("MessageText")).Text.Contains("일괄") |
| 287 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("MessageText") |
| 288 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("operation_cancel_sends_no_device_request",fake.Calls.Count==before+2) |
| 289 | assignment | 값을 대상에 대입합니다: accept=true |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ShowOperationMenu() |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i=>i.Header.ToString()=="이동 후 측정").RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>().Single(i=>i.Header.ToString()=="이동 후 측정") |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: map.ContextMenu!.Items.OfType<MenuItem>() |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: i.Header.ToString() |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 289 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("context_measurement_uses_selected_keys",fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.MoveMeasure&&fake.Calls.Last().Request.Keys.SequenceEqual([key])) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last().Request.Keys.SequenceEqual([key]) |
| 290 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((Button)view.FindName("StopButton")).RaiseEvent(new RoutedEventArgs(Button.ClickEvent)) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("StopButton") |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(Button.ClickEvent) |
| 291 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 291 | local-declaration | 지역 변수를 선언합니다: var callCount=fake.Calls.Count; |
| 291 | variable-initializer | 변수의 초기값을 지정합니다: callCount=fake.Calls.Count |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("stop_is_immediate_without_confirmation",fake.Calls.Count==callCount+1&&fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.Stop) |
| 292 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("calculate_description_does_not_claim_saved",CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Calculate,snapshot,3).Contains("현재 Cell")) |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Calculate,snapshot,3).Contains("현재 Cell") |
| 293 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.Calculate,snapshot,3) |
| 294 | assignment | 값을 대상에 대입합니다: RemainingCount=3 |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("retry_description_no_implicit_correction",CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining,snapshot with{RemainingCount=3},0).Contains("재개하지")) |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining,snapshot with{RemainingCount=3},0).Contains("재개하지") |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionView.DescribeAction(EN_MANUAL_INSPECTION_UI_ACTION.RetryRemaining,snapshot with{RemainingCount=3},0) |
| 295 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiResultFile("synthetic/other-fine.csv","Fine · synthetic", "G",DateTimeOffset.UtcNow,"FINE") |
| 295 | local-declaration | 지역 변수를 선언합니다: var recent=new CManualInspectionUiResultFile("synthetic/other-fine.csv","Fine · synthetic", "G",DateTimeOffset.UtcNow,"FINE"); |
| 295 | variable-initializer | 변수의 초기값을 지정합니다: recent=new CManualInspectionUiResultFile("synthetic/other-fine.csv","Fine · synthetic", "G",DateTimeOffset.UtcNow,"FINE") |
| 296 | assignment | 값을 대상에 대입합니다: Version=103 |
| 296 | assignment | 값을 대상에 대입합니다: RecentResults=[recent] |
| 296 | assignment | 값을 대상에 대입합니다: accept=true |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(snapshot with{Version=103,RecentResults=[recent]}) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Files_Click",view,new RoutedEventArgs()) |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 297 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("FilesButton") |
| 297 | local-declaration | 지역 변수를 선언합니다: var menu=((Button)view.FindName("FilesButton")).ContextMenu!; |
| 297 | variable-initializer | 변수의 초기값을 지정합니다: menu=((Button)view.FindName("FilesButton")).ContextMenu! |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(x=>x.Header.ToString()!.Contains("가져오기")).RaiseEvent(new RoutedEventArgs(MenuItem.ClickEvent)) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Single(x=>x.Header.ToString()!.Contains("가져오기")) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("가져오기") |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs(MenuItem.ClickEvent) |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("integrated_import_delegates_picker_and_keeps_current_version",fake.Calls.Last().Action==EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle&&fake.Calls.Last().Request.ResultPath is null&&fake.Calls.Last().Request.Exp… |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 299 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Calls.Last() |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("integrated_import_remains_immediate_and_does_not_request_motion_confirmation",fake.Calls[^1].Action==EN_MANUAL_INSPECTION_UI_ACTION.ImportOffsetBundle&&confirmations.Last().Title.Contains("이동")) |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations.Last().Title.Contains("이동") |
| 300 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmations.Last() |
| 301 | assignment | 값을 대상에 대입합니다: menu.IsOpen=false |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("file_menu_contains_only_integrated_import_and_current_csv_without_session_or_recent_list",menu.Items.OfType<MenuItem>().Count()==2&&menu.Items.OfType<MenuItem>().Count(x=>x.Header.ToString()!.Contains("통합 Offset 파일… |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Count() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Count(x=>x.Header.ToString()!.Contains("통합 Offset 파일 가져오기")) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("통합 Offset 파일 가져오기") |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().Count(x=>x.Header.ToString()!.Contains("내보내기")&&x.Header.ToString()!.Contains("CSV")) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("내보내기") |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("CSV") |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>().All(x=>!x.Header.ToString()!.Contains("세션")&&!x.Header.ToString()!.Contains("최근")&&!x.Header.ToString()!.Contains("SIM")) |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: menu.Items.OfType<MenuItem>() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("세션") |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("최근") |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString()!.Contains("SIM") |
| 301 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: x.Header.ToString() |
| 302 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[10,20,30] |
| 302 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.AppliedLevel(sample,initial) |
| 302 | local-declaration | 지역 변수를 선언합니다: var oldLevel=CManualInspectionDrawing.AppliedLevel(sample,initial); |
| 302 | local-declaration | 지역 변수를 선언합니다: var changed=initial with{LevelBoundsUm=[10,20,30]}; |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: oldLevel=CManualInspectionDrawing.AppliedLevel(sample,initial) |
| 302 | variable-initializer | 변수의 초기값을 지정합니다: changed=initial with{LevelBoundsUm=[10,20,30]} |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("new_common_bounds_recolor_existing_offsets",oldLevel==1&&CManualInspectionDrawing.AppliedLevel(sample,changed)==0) |
| 303 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.AppliedLevel(sample,changed) |
| 304 | assignment | 값을 대상에 대입합니다: Version=104 |
| 304 | assignment | 값을 대상에 대입합니다: LevelBoundsUm=[10,20,30] |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: fake.Replace(snapshot with{Version=104,LevelBoundsUm=[10,20,30]}) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_focusKey",snapshot.Points[0].Key) |
| 304 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().First() |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>() |
| 305 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ResultGrid") |
| 305 | local-declaration | 지역 변수를 선언합니다: var firstRow=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().First(); |
| 305 | variable-initializer | 변수의 초기값을 지정합니다: firstRow=((IEnumerable)((DataGrid)view.FindName("ResultGrid")).ItemsSource).Cast<object>().First() |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("table_and_detail_use_same_current_level_scale",firstRow.GetType().GetProperty("MeasurementLevelText")!.GetValue(firstRow)?.ToString()=="L1"&&((TextBlock)view.FindName("PointJudgesText")).Text.Contains("NG")) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: firstRow.GetType().GetProperty("MeasurementLevelText")!.GetValue(firstRow) |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: firstRow.GetType().GetProperty("MeasurementLevelText") |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: firstRow.GetType() |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .ToString() |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((TextBlock)view.FindName("PointJudgesText")).Text.Contains("NG") |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("PointJudgesText") |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Set(view,"_focusKey",snapshot.Points[1].Key) |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"Refresh") |
| 308 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>throw new InvalidOperationException("Representative selection must not open confirmation") |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Representative selection must not open confirmation") |
| 308 | local-declaration | 지역 변수를 선언합니다: var confirmsBeforeReference=confirmations.Count; |
| 308 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Representative selection must not open confirmation") |
| 308 | variable-initializer | 변수의 초기값을 지정합니다: confirmsBeforeReference=confirmations.Count |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Invoke(view,"SetReference_Click",view,new RoutedEventArgs()) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RoutedEventArgs() |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("representative_selection_is_immediate_without_confirmation",Field<string?>(view,"_representativeKey")==snapshot.Points[1].Key&&confirmations.Count==confirmsBeforeReference) |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Field<string?>(view,"_representativeKey") |
| 311 | assignment | 값을 대상에 대입합니다: view.ConfirmationForTesting=(_,_,_)=>false |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((ScrollViewer)view.FindName("WorkspaceScroll")).ScrollToTop() |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("WorkspaceScroll") |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"simplified-dark.png") |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LoadResources("Light") |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 313 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"simplified-light.png") |
| 314 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("ReferenceSection")).IsExpanded=true |
| 314 | assignment | 값을 대상에 대입합니다: ((Expander)view.FindName("CorrectionSection")).IsExpanded=true |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("ReferenceSection") |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.FindName("CorrectionSection") |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Pump() |
| 314 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Render(view,"simplified-expanded-light.png") |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Close() |
| 315 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Shutdown() |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Test("sync_levels_unhandled",false,e.ToString()) |
| 317 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: e.ToString() |
| 317 | catch | 지정 예외를 처리합니다: catch (Exception e) |
| 318 | local-declaration | 지역 변수를 선언합니다: var result=new{schemaVersion="a3-manual-inspection-ui-sync-levels/1",passed=_failures==0,tests=Checks.Count,failures=_failures,scope="Native WPF with fake controller, applied/measurement Level policy, simplified controls and real  |
| 318 | variable-initializer | 변수의 초기값을 지정합니다: result=new{schemaVersion="a3-manual-inspection-ui-sync-levels/1",passed=_failures==0,tests=Checks.Count,failures=_failures,scope="Native WPF with fake controller, applied/measurement Level policy, simplified controls and real desc |
| 319 | assignment | 값을 대상에 대입합니다: WriteIndented=true |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.WriteAllText(Path.Combine(_output,"ui-sync-levels-results.json"),JsonSerializer.Serialize(result,new JsonSerializerOptions{WriteIndented=true})) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output,"ui-sync-levels-results.json") |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(result,new JsonSerializerOptions{WriteIndented=true}) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new JsonSerializerOptions{WriteIndented=true} |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Console.WriteLine(JsonSerializer.Serialize(new{result.passed,result.tests,result.failures})) |
| 319 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: JsonSerializer.Serialize(new{result.passed,result.tests,result.failures}) |
| 319 | conditional-expression | 조건에 따라 결과식을 선택합니다: _failures==0?0:1 |
| 319 | return | 호출자에게 값 또는 제어를 반환합니다: return _failures==0?0:1; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SyncLevels"]
 N0["L240 try"]
 M -->|포함| N0
 N1["L317 catch"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Brush` · L261–261

[tests/ManualInspection/UiHarness/Program.cs:261–261](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L261-L261)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Brush(Drilling.UI.Views.CManualInspectionUiPoint, string, Drilling.UI.Views.CManualInspectionUiSnapshot?) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| p | Drilling.UI.Views.CManualInspectionUiPoint | None | False /  |
| mode | string | None | True / "applied" |
| snapshot | Drilling.UI.Views.CManualInspectionUiSnapshot? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 261 | ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,p,mode,snapshot??initial)).Color.ToString | unresolved | None |
| 261 | CManualInspectionDrawing.PointBrush | candidate | OverloadResolutionFailure |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)CManualInspectionDrawing.PointBrush(view,p,mode,snapshot??initial)).Color.ToString() |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionDrawing.PointBrush(view,p,mode,snapshot??initial) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LoadResources` · L321–334

[tests/ManualInspection/UiHarness/Program.cs:321–334](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L321-L334)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.LoadResources(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| theme | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 323 | _application.Resources.Clear | unresolved | None |
| 323 | _application.Resources.MergedDictionaries.Clear | unresolved | None |
| 324 | File.OpenRead | unresolved | None |
| 324 | Path.Combine | resolved | string System.IO.Path.Combine(string, string, string) |
| 325 | _application.Resources.MergedDictionaries.Add | unresolved | None |
| 325 | XamlReader.Load | unresolved | None |
| 328 | XDocument.Load | resolved | System.Xml.Linq.XDocument System.Xml.Linq.XDocument.Load(string) |
| 328 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 329 | app.Descendants(presentation + "ResourceDictionary").First | resolved | System.Xml.Linq.XElement System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement>.First<System.Xml.Linq.XElement>() |
| 329 | app.Descendants | resolved | System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement> System.Xml.Linq.XContainer.Descendants(System.Xml.Linq.XName?) |
| 330 | new HashSet<string> | resolved | System.Collections.Generic.HashSet<string>.HashSet() |
| 331 | new XElement | resolved | System.Xml.Linq.XElement.XElement(System.Xml.Linq.XName, params object?[]) |
| 331 | new XAttribute | resolved | System.Xml.Linq.XAttribute.XAttribute(System.Xml.Linq.XName, object) |
| 332 | source.Elements().Where(el => needed.Contains(el.Attribute(x + "Key")?.Value ?? "")).Select | resolved | System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement> System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement>.Select<System.Xml.Linq.XElement, System.Xml.Linq.XElement>(System.Func<System.Xml.Linq.XElement, System.Xml.Linq.XElement>) |
| 332 | source.Elements().Where | resolved | System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement> System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement>.Where<System.Xml.Linq.XElement>(System.Func<System.Xml.Linq.XElement, bool>) |
| 332 | source.Elements | resolved | System.Collections.Generic.IEnumerable<System.Xml.Linq.XElement> System.Xml.Linq.XContainer.Elements() |
| 332 | needed.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 332 | el.Attribute | resolved | System.Xml.Linq.XAttribute? System.Xml.Linq.XElement.Attribute(System.Xml.Linq.XName) |
| 332 | new XElement | resolved | System.Xml.Linq.XElement.XElement(System.Xml.Linq.XElement) |
| 333 | _application.Resources.MergedDictionaries.Add | unresolved | None |
| 333 | XamlReader.Parse | unresolved | None |
| 333 | dictionary.ToString | resolved · 동적 구현 선택 가능 | string System.Xml.Linq.XNode.ToString() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Resources.Clear() |
| 323 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Resources.MergedDictionaries.Clear() |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.OpenRead(Path.Combine(_uiSource, "Themes", "Theme" + theme + ".xaml")) |
| 324 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource, "Themes", "Theme" + theme + ".xaml") |
| 324 | variable-initializer | 변수의 초기값을 지정합니다: stream = File.OpenRead(Path.Combine(_uiSource, "Themes", "Theme" + theme + ".xaml")) |
| 324 | using | 자원 사용과 정리 범위를 지정합니다: using (var stream = File.OpenRead(Path.Combine(_uiSource, "Themes", "Theme" + theme + ".xaml"))) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Resources.MergedDictionaries.Add((ResourceDictionary)XamlReader.Load(stream)) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: XamlReader.Load(stream) |
| 326 | local-declaration | 지역 변수를 선언합니다: XNamespace presentation = "http://schemas.microsoft.com/winfx/2006/xaml/presentation"; |
| 326 | variable-initializer | 변수의 초기값을 지정합니다: presentation = "http://schemas.microsoft.com/winfx/2006/xaml/presentation" |
| 327 | local-declaration | 지역 변수를 선언합니다: XNamespace x = "http://schemas.microsoft.com/winfx/2006/xaml"; |
| 327 | variable-initializer | 변수의 초기값을 지정합니다: x = "http://schemas.microsoft.com/winfx/2006/xaml" |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: XDocument.Load(Path.Combine(_uiSource, "App.xaml")) |
| 328 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_uiSource, "App.xaml") |
| 328 | local-declaration | 지역 변수를 선언합니다: var app = XDocument.Load(Path.Combine(_uiSource, "App.xaml")); |
| 328 | variable-initializer | 변수의 초기값을 지정합니다: app = XDocument.Load(Path.Combine(_uiSource, "App.xaml")) |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Descendants(presentation + "ResourceDictionary").First() |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: app.Descendants(presentation + "ResourceDictionary") |
| 329 | local-declaration | 지역 변수를 선언합니다: var source = app.Descendants(presentation + "ResourceDictionary").First(); |
| 329 | variable-initializer | 변수의 초기값을 지정합니다: source = app.Descendants(presentation + "ResourceDictionary").First() |
| 330 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new HashSet<string> { "PrimaryButton", "SecondaryButton", "PanelBorder", "PanelTitle", "PlainDataGridCell", "PlainDataGrid" } |
| 330 | local-declaration | 지역 변수를 선언합니다: var needed = new HashSet<string> { "PrimaryButton", "SecondaryButton", "PanelBorder", "PanelTitle", "PlainDataGridCell", "PlainDataGrid" }; |
| 330 | variable-initializer | 변수의 초기값을 지정합니다: needed = new HashSet<string> { "PrimaryButton", "SecondaryButton", "PanelBorder", "PanelTitle", "PlainDataGridCell", "PlainDataGrid" } |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XAttribute(XNamespace.Xmlns + "x", x) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XElement(presentation + "ResourceDictionary", new XAttribute(XNamespace.Xmlns + "x", x), source.Elements().Where(el => needed.Contains(el.Attribute(x + "Key")?.Value ?? "")).Select(el => new XElement(el))) |
| 331 | local-declaration | 지역 변수를 선언합니다: var dictionary = new XElement(presentation + "ResourceDictionary", new XAttribute(XNamespace.Xmlns + "x", x), source.Elements().Where(el => needed.Contains(el.Attribute(x + "Key")?.Value ?? "")).Select(el => new XElement(el))); |
| 331 | variable-initializer | 변수의 초기값을 지정합니다: dictionary = new XElement(presentation + "ResourceDictionary", new XAttribute(XNamespace.Xmlns + "x", x), source.Elements().Where(el => needed.Contains(el.Attribute(x + "Key")?.Value ?? "")).Select(el => new XElement(el))) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Elements().Where(el => needed.Contains(el.Attribute(x + "Key")?.Value ?? "")).Select(el => new XElement(el)) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Elements().Where(el => needed.Contains(el.Attribute(x + "Key")?.Value ?? "")) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: source.Elements() |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: needed.Contains(el.Attribute(x + "Key")?.Value ?? "") |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: el.Attribute(x + "Key") |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new XElement(el) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.Resources.MergedDictionaries.Add((ResourceDictionary)XamlReader.Parse(dictionary.ToString())) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: XamlReader.Parse(dictionary.ToString()) |
| 333 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: dictionary.ToString() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["LoadResources"]
 N0["L324 using"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Snapshot` · L335–349

[tests/ManualInspection/UiHarness/Program.cs:335–349](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L335-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CManualInspectionUiSnapshot Program.Snapshot(int) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | Drilling.UI.Views.CManualInspectionUiSnapshot |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| count | int | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 337 | Enumerable.Range(0, count).Select(i => new CManualInspectionUiPoint { Key = $"C{i / 80 + 1}:H{i % 2 + 1}:S{i % 80 + 1}:B11", CellNo = i / 80 + 1, HeadNo = i % 2 + 1, ShotNo = i % 80 + 1, BeamNo = 11, Row = i % 80 / 10, Column = i % 10, DesignXmm = i % 10 * 0.1, DesignYmm = i % 80 / 10 * 0.1, WorkingJudge = i % 11 == 0 ? "NG" : "OK", OriginalJudge =… | resolved | Drilling.UI.Views.CManualInspectionUiPoint[] System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint>.ToArray<Drilling.UI.Views.CManualInspectionUiPoint>() |
| 337 | Enumerable.Range(0, count).Select | resolved | System.Collections.Generic.IEnumerable<Drilling.UI.Views.CManualInspectionUiPoint> System.Collections.Generic.IEnumerable<int>.Select<int, Drilling.UI.Views.CManualInspectionUiPoint>(System.Func<int, Drilling.UI.Views.CManualInspectionUiPoint>) |
| 337 | Enumerable.Range | resolved | System.Collections.Generic.IEnumerable<int> System.Linq.Enumerable.Range(int, int) |
| 337 | new CManualInspectionUiPoint | resolved | Drilling.UI.Views.CManualInspectionUiPoint.CManualInspectionUiPoint() · Drilling.UI/Views/CManualInspectionUiContract.cs:41 |
| 347 | new CManualInspectionUiSnapshot | resolved | Drilling.UI.Views.CManualInspectionUiSnapshot.CManualInspectionUiSnapshot() · Drilling.UI/Views/CManualInspectionUiContract.cs:184 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, count) |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, count).Select(i => new CManualInspectionUiPoint { Key = $"C{i / 80 + 1}:H{i % 2 + 1}:S{i % 80 + 1}:B11", CellNo = i / 80 + 1, HeadNo = i % 2 + 1, ShotNo = i % 80 + 1, BeamNo = 11, Row = i % 80 / 10, C… |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Enumerable.Range(0, count).Select(i => new CManualInspectionUiPoint { Key = $"C{i / 80 + 1}:H{i % 2 + 1}:S{i % 80 + 1}:B11", CellNo = i / 80 + 1, HeadNo = i % 2 + 1, ShotNo = i % 80 + 1, BeamNo = 11, Row = i % 80 / 10, C… |
| 337 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiPoint { Key = $"C{i / 80 + 1}:H{i % 2 + 1}:S{i % 80 + 1}:B11", CellNo = i / 80 + 1, HeadNo = i % 2 + 1, ShotNo = i % 80 + 1, BeamNo = 11, Row = i % 80 / 10, Column = i % 10, DesignXmm = i % 10 * 0.… |
| 337 | local-declaration | 지역 변수를 선언합니다: var points = Enumerable.Range(0, count).Select(i => new CManualInspectionUiPoint { Key = $"C{i / 80 + 1}:H{i % 2 + 1}:S{i % 80 + 1}:B11", CellNo = i / 80 + 1, HeadNo = i % 2 + 1, ShotNo = i % 80 + 1, BeamNo = 11, Row = i % 80 / 10 |
| 337 | variable-initializer | 변수의 초기값을 지정합니다: points = Enumerable.Range(0, count).Select(i => new CManualInspectionUiPoint { Key = $"C{i / 80 + 1}:H{i % 2 + 1}:S{i % 80 + 1}:B11", CellNo = i / 80 + 1, HeadNo = i % 2 + 1, ShotNo = i % 80 + 1, BeamNo = 11, Row = i % 80 / 10, Co |
| 339 | assignment | 값을 대상에 대입합니다: Key = $"C{i / 80 + 1}:H{i % 2 + 1}:S{i % 80 + 1}:B11" |
| 339 | assignment | 값을 대상에 대입합니다: CellNo = i / 80 + 1 |
| 339 | assignment | 값을 대상에 대입합니다: HeadNo = i % 2 + 1 |
| 340 | assignment | 값을 대상에 대입합니다: ShotNo = i % 80 + 1 |
| 340 | assignment | 값을 대상에 대입합니다: BeamNo = 11 |
| 340 | assignment | 값을 대상에 대입합니다: Row = i % 80 / 10 |
| 340 | assignment | 값을 대상에 대입합니다: Column = i % 10 |
| 341 | assignment | 값을 대상에 대입합니다: DesignXmm = i % 10 * 0.1 |
| 341 | assignment | 값을 대상에 대입합니다: DesignYmm = i % 80 / 10 * 0.1 |
| 342 | assignment | 값을 대상에 대입합니다: WorkingJudge = i % 11 == 0 ? "NG" : "OK" |
| 342 | assignment | 값을 대상에 대입합니다: OriginalJudge = "OK" |
| 342 | assignment | 값을 대상에 대입합니다: WorkingXUm = i % 8 - 3.5 |
| 342 | conditional-expression | 조건에 따라 결과식을 선택합니다: i % 11 == 0 ? "NG" : "OK" |
| 343 | assignment | 값을 대상에 대입합니다: WorkingYUm = (i % 5 - 2) * 1.2 |
| 343 | assignment | 값을 대상에 대입합니다: OriginalXUm = i % 8 - 3.5 |
| 343 | assignment | 값을 대상에 대입합니다: OriginalYUm = (i % 5 - 2) * 1.2 |
| 344 | assignment | 값을 대상에 대입합니다: Source = i % 23 == 0 ? "MANUAL" : "MEASURED" |
| 344 | assignment | 값을 대상에 대입합니다: IsProxy = i % 23 == 0 |
| 344 | assignment | 값을 대상에 대입합니다: ReferenceKey = i % 23 == 0 ? "C1:H1:S2:B11" : "" |
| 344 | conditional-expression | 조건에 따라 결과식을 선택합니다: i % 23 == 0 ? "MANUAL" : "MEASURED" |
| 344 | conditional-expression | 조건에 따라 결과식을 선택합니다: i % 23 == 0 ? "C1:H1:S2:B11" : "" |
| 345 | assignment | 값을 대상에 대입합니다: BaseXUm = i%4*7 |
| 345 | assignment | 값을 대상에 대입합니다: BaseYUm = -1 |
| 345 | assignment | 값을 대상에 대입합니다: HasAppliedOffset=i%7!=0 |
| 345 | assignment | 값을 대상에 대입합니다: AppliedLevel=i%4 |
| 345 | assignment | 값을 대상에 대입합니다: DisplayedMeasurementOrigin=i%2==0?"ROUGH · 합성 시험":"FINE · 합성 시험" |
| 345 | assignment | 값을 대상에 대입합니다: MeasurementSourcePath="synthetic/measurement.csv" |
| 345 | assignment | 값을 대상에 대입합니다: Details = "Synthetic test measurement only; DESIGN µm." |
| 345 | conditional-expression | 조건에 따라 결과식을 선택합니다: i%2==0?"ROUGH · 합성 시험":"FINE · 합성 시험" |
| 347 | assignment | 값을 대상에 대입합니다: Version = 7 |
| 347 | assignment | 값을 대상에 대입합니다: RecipeId = "A3_QA" |
| 347 | assignment | 값을 대상에 대입합니다: RunId = "native-qa" |
| 347 | assignment | 값을 대상에 대입합니다: ActiveRevisionId = "QA-R0001" |
| 347 | assignment | 값을 대상에 대입합니다: Points = points |
| 347 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CManualInspectionUiSnapshot { Version = 7, RecipeId = "A3_QA", RunId = "native-qa", ActiveRevisionId = "QA-R0001", Points = points, StatusText = "독립 WPF 테스트 · 실제 설비 연결 없음", PersistenceText = "QA · 임시 출력만 사용" } |
| 347 | return | 호출자에게 값 또는 제어를 반환합니다: return new CManualInspectionUiSnapshot { Version = 7, RecipeId = "A3_QA", RunId = "native-qa", ActiveRevisionId = "QA-R0001", Points = points, StatusText = "독립 WPF 테스트 · 실제 설비 연결 없음", PersistenceText = "QA · 임시 출력만 사용" }; |
| 348 | assignment | 값을 대상에 대입합니다: StatusText = "독립 WPF 테스트 · 실제 설비 연결 없음" |
| 348 | assignment | 값을 대상에 대입합니다: PersistenceText = "QA · 임시 출력만 사용" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ResourceColor` · L350–350

[tests/ManualInspection/UiHarness/Program.cs:350–350](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L350-L350)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Program.ResourceColor(string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | string |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| key | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 350 | ((SolidColorBrush)_application.FindResource(key)).Color.ToString | unresolved | None |
| 350 | _application.FindResource | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((SolidColorBrush)_application.FindResource(key)).Color.ToString() |
| 350 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _application.FindResource(key) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Render` · L351–355

[tests/ManualInspection/UiHarness/Program.cs:351–355](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L351-L355)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Render(FrameworkElement, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | FrameworkElement | None | False /  |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 353 | view.UpdateLayout | unresolved | None |
| 353 | new RenderTargetBitmap | unresolved | None |
| 353 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 353 | Math.Ceiling | candidate | OverloadResolutionFailure |
| 353 | image.Render | unresolved | None |
| 354 | new PngBitmapEncoder | unresolved | None |
| 354 | encoder.Frames.Add | unresolved | None |
| 354 | BitmapFrame.Create | unresolved | None |
| 354 | File.Create | unresolved | None |
| 354 | Path.Combine | resolved | string System.IO.Path.Combine(string, string) |
| 354 | encoder.Save | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: view.UpdateLayout() |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new RenderTargetBitmap((int)Math.Ceiling(view.ActualWidth), (int)Math.Ceiling(view.ActualHeight), 96, 96, PixelFormats.Pbgra32) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(view.ActualWidth) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Math.Ceiling(view.ActualHeight) |
| 353 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: image.Render(view) |
| 353 | local-declaration | 지역 변수를 선언합니다: var image = new RenderTargetBitmap((int)Math.Ceiling(view.ActualWidth), (int)Math.Ceiling(view.ActualHeight), 96, 96, PixelFormats.Pbgra32); |
| 353 | variable-initializer | 변수의 초기값을 지정합니다: image = new RenderTargetBitmap((int)Math.Ceiling(view.ActualWidth), (int)Math.Ceiling(view.ActualHeight), 96, 96, PixelFormats.Pbgra32) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new PngBitmapEncoder() |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: encoder.Frames.Add(BitmapFrame.Create(image)) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BitmapFrame.Create(image) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: File.Create(Path.Combine(_output, name)) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.Combine(_output, name) |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: encoder.Save(stream) |
| 354 | local-declaration | 지역 변수를 선언합니다: var encoder = new PngBitmapEncoder(); |
| 354 | using-declaration | 정리할 자원을 선언합니다: using var stream = File.Create(Path.Combine(_output, name)); |
| 354 | variable-initializer | 변수의 초기값을 지정합니다: encoder = new PngBitmapEncoder() |
| 354 | variable-initializer | 변수의 초기값을 지정합니다: stream = File.Create(Path.Combine(_output, name)) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Pump` · L356–359

[tests/ManualInspection/UiHarness/Program.cs:356–359](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L356-L359)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Pump() |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 358 | new DispatcherFrame | unresolved | None |
| 358 | Dispatcher.CurrentDispatcher.BeginInvoke | unresolved | None |
| 358 | new Action | unresolved | None |
| 358 | Dispatcher.PushFrame | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 358 | assignment | 값을 대상에 대입합니다: frame.Continue = false |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherFrame() |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.CurrentDispatcher.BeginInvoke(DispatcherPriority.ApplicationIdle, new Action(() => frame.Continue = false)) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Action(() => frame.Continue = false) |
| 358 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.PushFrame(frame) |
| 358 | local-declaration | 지역 변수를 선언합니다: var frame = new DispatcherFrame(); |
| 358 | variable-initializer | 변수의 초기값을 지정합니다: frame = new DispatcherFrame() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Private` · L360–360

[tests/ManualInspection/UiHarness/Program.cs:360–360](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L360-L360)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Program.Private(object, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | object |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | object | None | False /  |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 360 | owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.GetValue | resolved | object? System.Reflection.FieldInfo.GetValue(object?) |
| 360 | owner.GetType().GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 360 | owner.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.GetValue(owner) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic) |
| 360 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Slots` · L361–363

[tests/ManualInspection/UiHarness/Program.cs:361–363](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L361-L363)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.Dictionary<string, Rect> Program.Slots(object) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | System.Collections.Generic.Dictionary<string, Rect> |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| map | object | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 361 | ((IEnumerable)Private(map, "_slots")).Cast<object>().ToDictionary | candidate | OverloadResolutionFailure |
| 361 | ((IEnumerable)Private(map, "_slots")).Cast<object> | resolved | System.Collections.Generic.IEnumerable<object> System.Collections.IEnumerable.Cast<object>() |
| 361 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 362 | item.GetType().GetProperty("Point")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 362 | item.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 362 | item.GetType | resolved | System.Type object.GetType() |
| 363 | item.GetType().GetProperty("Bounds")!.GetValue | resolved | object? System.Reflection.PropertyInfo.GetValue(object?) |
| 363 | item.GetType().GetProperty | resolved | System.Reflection.PropertyInfo? System.Type.GetProperty(string) |
| 363 | item.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)Private(map, "_slots")).Cast<object>() |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(map, "_slots") |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ((IEnumerable)Private(map, "_slots")).Cast<object>().ToDictionary( item => ((CManualInspectionUiPoint)item.GetType().GetProperty("Point")!.GetValue(item)!).Key, item => (Rect)item.GetType().GetProperty("Bounds")!.GetValu… |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Point")!.GetValue(item) |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Point") |
| 362 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType() |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Bounds")!.GetValue(item) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType().GetProperty("Bounds") |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Field` · L364–364

[tests/ManualInspection/UiHarness/Program.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L364-L364)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | T Program.Field<T>(object, string) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | T |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | object | None | False /  |
| name | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 364 | Private | candidate | AmbiguousSourceDeclarationsOrProjectContainers |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Private(owner, name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Set` · L365–365

[tests/ManualInspection/UiHarness/Program.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L365-L365)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Set(object, string, object) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | object | None | False /  |
| name | string | None | False /  |
| value | object | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 365 | owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.SetValue | resolved | void System.Reflection.FieldInfo.SetValue(object?, object?) |
| 365 | owner.GetType().GetField | resolved | System.Reflection.FieldInfo? System.Type.GetField(string, System.Reflection.BindingFlags) |
| 365 | owner.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.SetValue(owner, value) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetField(name, BindingFlags.Instance &#124; BindingFlags.NonPublic) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Invoke` · L366–366

[tests/ManualInspection/UiHarness/Program.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L366-L366)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object? Program.Invoke(object, string, params object[]) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | object? |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| owner | object | None | False /  |
| name | string | None | False /  |
| args | object[] | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 366 | owner.GetType().GetMethod(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.Invoke | resolved | object? System.Reflection.MethodBase.Invoke(object?, object?[]?) |
| 366 | owner.GetType().GetMethod | resolved | System.Reflection.MethodInfo? System.Type.GetMethod(string, System.Reflection.BindingFlags) |
| 366 | owner.GetType | resolved | System.Type object.GetType() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetMethod(name, BindingFlags.Instance &#124; BindingFlags.NonPublic)!.Invoke(owner, args) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType().GetMethod(name, BindingFlags.Instance &#124; BindingFlags.NonPublic) |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: owner.GetType() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Test` · L367–367

[tests/ManualInspection/UiHarness/Program.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/9864b096b93ac57652014d5b64393d6f3bd50097/tests/ManualInspection/UiHarness/Program.cs#L367-L367)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Program.Test(string, bool, object?) |
| 접근/수식자 | Private / private, static |
| 반환/값 타입 | void |
| 소속 타입 | source:tests/ManualInspection/UiHarness/Program.cs:1190:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string | None | False /  |
| passed | bool | None | False /  |
| details | object? | None | True / null |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 367 | Checks.Add | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Checks.Add(new { name, passed, details }) |
| 367 | if | 조건에 따라 분기합니다: if (!passed) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Test"]
 N0["L367 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/tests/ManualInspection/UiHarness/Program.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
