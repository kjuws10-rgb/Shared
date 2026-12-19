# Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 2d98d497257156d7aef812cdc03a197a72c41f469fc9c2bd9562b5e9f8e2e5f3 |
| 파일 분류 | code |
| 원본 크기/행 | 21,914 bytes / 412 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/b44964986cc097d6aaca.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CManualStageMoveOperation | ClassDeclaration | 12–65 | CManualStageMoveOperation |
| CManualPowerStagePanel | ClassDeclaration | 67–377 | CManualPowerStagePanel: INotifyPropertyChanged |
| CManualPowerStageAxis | ClassDeclaration | 379–412 | CManualPowerStageAxis: INotifyPropertyChanged |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _sync | FieldDeclaration | L16–16 | object Drilling.UI.Menu.Menus.CManualStageMoveOperation._sync |
| _cancellation | FieldDeclaration | L17–17 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualStageMoveOperation._cancellation |
| _completion | FieldDeclaration | L18–18 | System.Threading.Tasks.TaskCompletionSource<bool>? Drilling.UI.Menu.Menus.CManualStageMoveOperation._completion |
| Changed | EventFieldDeclaration | L19–19 | System.Action? Drilling.UI.Menu.Menus.CManualStageMoveOperation.Changed |
| IsRunning | PropertyDeclaration | L20–20 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsRunning |
| get_IsRunning | GetAccessorDeclaration | L20–20 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsRunning.get |
| IsStopping | PropertyDeclaration | L21–21 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsStopping |
| get_IsStopping | GetAccessorDeclaration | L21–21 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsStopping.get |
| CanStop | PropertyDeclaration | L22–22 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.CanStop |
| Move | MethodDeclaration | L24–49 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) |
| StopAsync | MethodDeclaration | L51–51 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.StopAsync() |
| StopAsync | MethodDeclaration | L52–62 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.StopAsync(bool) |
| Stop | MethodDeclaration | L63–63 | void Drilling.UI.Menu.Menus.CManualStageMoveOperation.Stop() |
| Stop | MethodDeclaration | L64–64 | void Drilling.UI.Menu.Menus.CManualStageMoveOperation.Stop(bool) |
| _readCachedStatus | FieldDeclaration | L69–69 | System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>> Drilling.UI.Menu.Menus.CManualPowerStagePanel._readCachedStatus |
| _readConnectionState | FieldDeclaration | L70–70 | System.Func<Drilling.Common.Interface.EN_COMM_STATE> Drilling.UI.Menu.Menus.CManualPowerStagePanel._readConnectionState |
| _confirm | FieldDeclaration | L71–71 | System.Func<string, bool> Drilling.UI.Menu.Menus.CManualPowerStagePanel._confirm |
| _warn | FieldDeclaration | L72–72 | System.Action<string> Drilling.UI.Menu.Menus.CManualPowerStagePanel._warn |
| _simulation | FieldDeclaration | L73–73 | Drilling.Common.Motion.CManualStageMotionSimulation Drilling.UI.Menu.Menus.CManualPowerStagePanel._simulation |
| _stageMove | FieldDeclaration | L74–74 | Drilling.UI.Menu.Menus.CManualStageMoveOperation? Drilling.UI.Menu.Menus.CManualPowerStagePanel._stageMove |
| _animation | FieldDeclaration | L75–75 | DispatcherTimer Drilling.UI.Menu.Menus.CManualPowerStagePanel._animation |
| _connectionState | FieldDeclaration | L76–76 | Drilling.Common.Interface.EN_COMM_STATE Drilling.UI.Menu.Menus.CManualPowerStagePanel._connectionState |
| _active | FieldDeclaration | L77–77 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._active |
| _activeViews | FieldDeclaration | L78–78 | System.Collections.Generic.HashSet<object> Drilling.UI.Menu.Menus.CManualPowerStagePanel._activeViews |
| _measurementRunning | FieldDeclaration | L79–79 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._measurementRunning |
| _confirming | FieldDeclaration | L80–80 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._confirming |
| _generation | FieldDeclaration | L81–81 | int Drilling.UI.Menu.Menus.CManualPowerStagePanel._generation |
| _reserved | FieldDeclaration | L82–82 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._reserved |
| _sharedMoveRunning | FieldDeclaration | L83–83 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._sharedMoveRunning |
| _isStepJogEnabled | FieldDeclaration | L84–84 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._isStepJogEnabled |
| _jogStepDistance | FieldDeclaration | L85–85 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel._jogStepDistance |
| _jogStepSpeed | FieldDeclaration | L85–85 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel._jogStepSpeed |
| _stepJogRunning | FieldDeclaration | L86–86 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._stepJogRunning |
| _stepJogCancellation | FieldDeclaration | L87–87 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualPowerStagePanel._stepJogCancellation |
| _motionMessage | FieldDeclaration | L88–88 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel._motionMessage |
| PropertyChanged | EventFieldDeclaration | L89–89 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Menu.Menus.CManualPowerStagePanel.PropertyChanged |
| Axes | PropertyDeclaration | L90–90 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.CManualPowerStageAxis> Drilling.UI.Menu.Menus.CManualPowerStagePanel.Axes |
| get_Axes | GetAccessorDeclaration | L90–90 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.CManualPowerStageAxis> Drilling.UI.Menu.Menus.CManualPowerStagePanel.Axes.get |
| StopCommand | PropertyDeclaration | L91–91 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopCommand |
| get_StopCommand | GetAccessorDeclaration | L91–91 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopCommand.get |
| MoveAllowed | PropertyDeclaration | L92–92 | System.Func<bool>? Drilling.UI.Menu.Menus.CManualPowerStagePanel.MoveAllowed |
| get_MoveAllowed | GetAccessorDeclaration | L92–92 | System.Func<bool>? Drilling.UI.Menu.Menus.CManualPowerStagePanel.MoveAllowed.get |
| set_MoveAllowed | SetAccessorDeclaration | L92–92 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.MoveAllowed.set |
| Mode | PropertyDeclaration | L93–93 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.Mode |
| ModeBackground | PropertyDeclaration | L94–99 | Brush Drilling.UI.Menu.Menus.CManualPowerStagePanel.ModeBackground |
| IsSimulation | PropertyDeclaration | L100–100 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsSimulation |
| CanMove | PropertyDeclaration | L101–103 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanMove |
| JogInputGeneration | PropertyDeclaration | L104–104 | int Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogInputGeneration |
| CanJog | PropertyDeclaration | L105–105 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanJog |
| CanStop | PropertyDeclaration | L106–106 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanStop |
| CanEdit | PropertyDeclaration | L107–108 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanEdit |
| IsStepJogEnabled | PropertyDeclaration | L109–121 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsStepJogEnabled |
| get_IsStepJogEnabled | GetAccessorDeclaration | L111–111 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsStepJogEnabled.get |
| set_IsStepJogEnabled | SetAccessorDeclaration | L112–120 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsStepJogEnabled.set |
| JogStepDistance | PropertyDeclaration | L122–126 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepDistance |
| get_JogStepDistance | GetAccessorDeclaration | L124–124 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepDistance.get |
| set_JogStepDistance | SetAccessorDeclaration | L125–125 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepDistance.set |
| JogStepSpeed | PropertyDeclaration | L127–131 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepSpeed |
| get_JogStepSpeed | GetAccessorDeclaration | L129–129 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepSpeed.get |
| set_JogStepSpeed | SetAccessorDeclaration | L130–130 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepSpeed.set |
| JogHint | PropertyDeclaration | L132–132 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogHint |
| StatusText | PropertyDeclaration | L133–142 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.StatusText |
| .ctor | ConstructorDeclaration | L144–166 | Drilling.UI.Menu.Menus.CManualPowerStagePanel.CManualPowerStagePanel(System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>>, System.Action<string>, System.Func<string, bool>, Drilling.Common.Motion.CManualStageMotionSimulation?, System.Func<Drilling.Common.Interface.EN_COMM_STATE>?, Drilling.UI.Menu.Menus.CManualStageMoveOperation?) |
| SetViewActive | MethodDeclaration | L170–175 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetViewActive(object, bool) |
| SetActive | MethodDeclaration | L177–189 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetActive(bool) |
| SetMeasurementRunning | MethodDeclaration | L191–197 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetMeasurementRunning(bool) |
| Refresh | MethodDeclaration | L199–223 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() |
| RefreshSimulation | MethodDeclaration | L225–238 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.RefreshSimulation() |
| Move | MethodDeclaration | L240–269 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualPowerStagePanel.Move(Drilling.UI.Menu.Menus.CManualPowerStageAxis, bool) |
| StartJog | MethodDeclaration | L271–286 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.StartJog(string) |
| StepJogAsync | MethodDeclaration | L288–349 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualPowerStagePanel.StepJogAsync(string) |
| StopHoldJog | MethodDeclaration | L351–356 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopHoldJog() |
| Stop | MethodDeclaration | L358–368 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Stop(bool) |
| UpdateCommands | MethodDeclaration | L370–375 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() |
| Notify | MethodDeclaration | L376–376 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) |
| _absolute | FieldDeclaration | L381–381 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._absolute |
| _relative | FieldDeclaration | L381–381 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._relative |
| _absoluteSpeed | FieldDeclaration | L382–382 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._absoluteSpeed |
| _relativeSpeed | FieldDeclaration | L382–382 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._relativeSpeed |
| PropertyChanged | EventFieldDeclaration | L383–383 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Menu.Menus.CManualPowerStageAxis.PropertyChanged |
| Axis | PropertyDeclaration | L384–384 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS Drilling.UI.Menu.Menus.CManualPowerStageAxis.Axis |
| get_Axis | GetAccessorDeclaration | L384–384 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS Drilling.UI.Menu.Menus.CManualPowerStageAxis.Axis.get |
| Name | PropertyDeclaration | L385–385 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Name |
| get_Name | GetAccessorDeclaration | L385–385 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Name.get |
| SnapshotName | PropertyDeclaration | L386–386 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SnapshotName |
| get_SnapshotName | GetAccessorDeclaration | L386–386 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SnapshotName.get |
| Absolute | PropertyDeclaration | L387–387 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Absolute |
| get_Absolute | GetAccessorDeclaration | L387–387 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Absolute.get |
| set_Absolute | SetAccessorDeclaration | L387–387 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Absolute.set |
| Relative | PropertyDeclaration | L388–388 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Relative |
| get_Relative | GetAccessorDeclaration | L388–388 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Relative.get |
| set_Relative | SetAccessorDeclaration | L388–388 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Relative.set |
| AbsoluteSpeed | PropertyDeclaration | L389–389 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteSpeed |
| get_AbsoluteSpeed | GetAccessorDeclaration | L389–389 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteSpeed.get |
| set_AbsoluteSpeed | SetAccessorDeclaration | L389–389 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteSpeed.set |
| RelativeSpeed | PropertyDeclaration | L390–390 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeSpeed |
| get_RelativeSpeed | GetAccessorDeclaration | L390–390 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeSpeed.get |
| set_RelativeSpeed | SetAccessorDeclaration | L390–390 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeSpeed.set |
| Position | PropertyDeclaration | L391–391 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Position |
| get_Position | GetAccessorDeclaration | L391–391 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Position.get |
| set_Position | SetAccessorDeclaration | L391–391 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Position.set |
| FPosition | PropertyDeclaration | L392–392 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPosition |
| get_FPosition | GetAccessorDeclaration | L392–392 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPosition.get |
| set_FPosition | SetAccessorDeclaration | L392–392 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPosition.set |
| Speed | PropertyDeclaration | L393–393 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Speed |
| get_Speed | GetAccessorDeclaration | L393–393 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Speed.get |
| set_Speed | SetAccessorDeclaration | L393–393 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Speed.set |
| PositionMessage | PropertyDeclaration | L394–394 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.PositionMessage |
| get_PositionMessage | GetAccessorDeclaration | L394–394 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.PositionMessage.get |
| set_PositionMessage | SetAccessorDeclaration | L394–394 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.PositionMessage.set |
| FPositionMessage | PropertyDeclaration | L395–395 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPositionMessage |
| get_FPositionMessage | GetAccessorDeclaration | L395–395 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPositionMessage.get |
| set_FPositionMessage | SetAccessorDeclaration | L395–395 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPositionMessage.set |
| SpeedMessage | PropertyDeclaration | L396–396 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SpeedMessage |
| get_SpeedMessage | GetAccessorDeclaration | L396–396 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SpeedMessage.get |
| set_SpeedMessage | SetAccessorDeclaration | L396–396 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.SpeedMessage.set |
| AbsoluteCommand | PropertyDeclaration | L397–397 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteCommand |
| get_AbsoluteCommand | GetAccessorDeclaration | L397–397 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteCommand.get |
| RelativeCommand | PropertyDeclaration | L398–398 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeCommand |
| get_RelativeCommand | GetAccessorDeclaration | L398–398 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeCommand.get |
| .ctor | ConstructorDeclaration | L399–404 | Drilling.UI.Menu.Menus.CManualPowerStageAxis.CManualPowerStageAxis(Drilling.UI.Menu.Menus.CManualPowerStagePanel, Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, string, string) |
| SetFeedback | MethodDeclaration | L405–410 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.SetFeedback(string, string, string, string, string, string) |
| Notify | MethodDeclaration | L411–411 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Notify(string?) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_sync` · L16–16

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:16–16](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L16-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | object Drilling.UI.Menu.Menus.CManualStageMoveOperation._sync |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | object |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 16 | new | resolved | object.Object() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 16 | variable-initializer | 변수의 초기값을 지정합니다: _sync = new() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_cancellation` · L17–17

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualStageMoveOperation._cancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_completion` · L18–18

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource<bool>? Drilling.UI.Menu.Menus.CManualStageMoveOperation._completion |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `Changed` · L19–19

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action? Drilling.UI.Menu.Menus.CManualStageMoveOperation.Changed |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.Action? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsRunning` · L20–20

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsRunning |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsRunning` · L20–20

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsRunning.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 20 | return | 호출자에게 값 또는 제어를 반환합니다: return _cancellation is not null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["get_IsRunning"]
 N0["L20 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsStopping` · L21–21

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsStopping |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsStopping` · L21–21

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.IsStopping.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 21 | return | 호출자에게 값 또는 제어를 반환합니다: return _cancellation?.IsCancellationRequested == true; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["get_IsStopping"]
 N0["L21 lock"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanStop` · L22–22

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualStageMoveOperation.CanStop |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 22 | .Invoke | resolved · 동적 구현 선택 가능 | bool System.Func<bool>.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L24–49

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:24–49](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L24-L49)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| value | double | None | False /  |
| relative | bool | None | False /  |
| speed | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:262–262](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L262-L262) | _stageMove.Move | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:325–325](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L325-L325) | _stageMove.Move | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:3966–3966](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L3966-L3966) | ManualStageMoveOperation.Move | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7563–7563](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7563-L7563) | _stageMove.Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 31 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 32 | new | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 33 | new | resolved | System.Threading.Tasks.TaskCompletionSource<bool>.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |
| 37 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 39 | cancellation.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 40 | move | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, System.Threading.CancellationToken, System.Threading.Tasks.Task>.Invoke(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double, System.Threading.CancellationToken) |
| 45 | cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 46 | completion.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource<bool>.TrySetResult(bool) |
| 47 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | local-declaration | 지역 변수를 선언합니다: CancellationTokenSource cancellation; |
| 27 | local-declaration | 지역 변수를 선언합니다: TaskCompletionSource<bool> completion; |
| 28 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 30 | if | 조건에 따라 분기합니다: if (_cancellation is not null) |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("수동 Stage/Review 이동 또는 정리 작업이 진행 중입니다.") |
| 31 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("수동 Stage/Review 이동 또는 정리 작업이 진행 중입니다."); |
| 32 | assignment | 값을 대상에 대입합니다: _cancellation = cancellation = new() |
| 32 | assignment | 값을 대상에 대입합니다: cancellation = new() |
| 32 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 33 | assignment | 값을 대상에 대입합니다: _completion = completion = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 33 | assignment | 값을 대상에 대입합니다: completion = new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 35 | try | 예외 처리 범위입니다: try |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Token.ThrowIfCancellationRequested() |
| 40 | await | 비동기 완료를 기다립니다: await move(axis, value, relative, speed, cancellation.Token) |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: move(axis, value, relative, speed, cancellation.Token) |
| 42 | finally | 종료 정리 구간입니다: finally |
| 44 | assignment | 값을 대상에 대입합니다: _cancellation = null |
| 44 | assignment | 값을 대상에 대입합니다: _completion = null |
| 44 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 45 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Dispose() |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: completion.TrySetResult(true) |
| 47 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Move"]
 N0["L28 lock"]
 M -->|포함| N0
 N1["L30 if"]
 N0 -->|포함| N1
 N2["L35 try"]
 M -->|포함| N2
 N3["L42 finally"]
 N2 -->|포함| N3
 N4["L44 lock"]
 N3 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopAsync` · L51–51

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L51-L51)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.StopAsync() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L63-L63) | StopAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 51 | StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.StopAsync(bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:52 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopAsync(false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopAsync` · L52–62

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:52–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L52-L62)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.StopAsync(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| includeSharedMove | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:51–51](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L51-L51) | StopAsync | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L64-L64) | StopAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 57 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 59 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |
| 60 | .Invoke | resolved · 동적 구현 선택 가능 | void System.Action.Invoke() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 54 | local-declaration | 지역 변수를 선언합니다: CancellationTokenSource? cancellation; |
| 55 | local-declaration | 지역 변수를 선언합니다: Task completion; |
| 56 | assignment | 값을 대상에 대입합니다: cancellation = _cancellation |
| 56 | assignment | 값을 대상에 대입합니다: completion = _completion?.Task ?? Task.CompletedTask |
| 56 | lock | 공유 상태의 임계 구역에 진입합니다: lock (_sync) |
| 57 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 57 | try | 예외 처리 범위입니다: try |
| 58 | catch | 지정 예외를 처리합니다: catch (ObjectDisposedException) |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 59 | if | 조건에 따라 분기합니다: if (includeSharedMove) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 61 | return | 호출자에게 값 또는 제어를 반환합니다: return completion; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopAsync"]
 N0["L56 lock"]
 M -->|포함| N0
 N1["L57 try"]
 M -->|포함| N1
 N2["L58 catch"]
 N1 -->|포함| N2
 N3["L59 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L63–63

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L63-L63)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualStageMoveOperation.Stop() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:461–461](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L461-L461) | .Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 63 | StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.StopAsync() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:51 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 63 | assignment | 값을 대상에 대입합니다: _ = StopAsync() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopAsync() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L64–64

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:64–64](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L64-L64)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualStageMoveOperation.Stop(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:380:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| includeSharedMove | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:363–363](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L363-L363) | .Stop | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:3989–3989](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L3989-L3989) | ManualStageMoveOperation.Stop | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:7588–7588](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L7588-L7588) | .Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 64 | StopAsync | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.StopAsync(bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:52 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 64 | assignment | 값을 대상에 대입합니다: _ = StopAsync(includeSharedMove) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopAsync(includeSharedMove) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_readCachedStatus` · L69–69

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:69–69](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L69-L69)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>> Drilling.UI.Menu.Menus.CManualPowerStagePanel._readCachedStatus |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_readConnectionState` · L70–70

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L70-L70)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<Drilling.Common.Interface.EN_COMM_STATE> Drilling.UI.Menu.Menus.CManualPowerStagePanel._readConnectionState |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<Drilling.Common.Interface.EN_COMM_STATE> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_confirm` · L71–71

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:71–71](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L71-L71)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string, bool> Drilling.UI.Menu.Menus.CManualPowerStagePanel._confirm |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Func<string, bool> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_warn` · L72–72

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:72–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L72-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Action<string> Drilling.UI.Menu.Menus.CManualPowerStagePanel._warn |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Action<string> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_simulation` · L73–73

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:73–73](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L73-L73)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.CManualStageMotionSimulation Drilling.UI.Menu.Menus.CManualPowerStagePanel._simulation |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.Common.Motion.CManualStageMotionSimulation |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stageMove` · L74–74

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:74–74](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L74-L74)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualStageMoveOperation? Drilling.UI.Menu.Menus.CManualPowerStagePanel._stageMove |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualStageMoveOperation? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_animation` · L75–75

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:75–75](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L75-L75)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | DispatcherTimer Drilling.UI.Menu.Menus.CManualPowerStagePanel._animation |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | DispatcherTimer |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_connectionState` · L76–76

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:76–76](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L76-L76)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Interface.EN_COMM_STATE Drilling.UI.Menu.Menus.CManualPowerStagePanel._connectionState |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Interface.EN_COMM_STATE |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: _connectionState = EN_COMM_STATE.Offline |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_active` · L77–77

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:77–77](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L77-L77)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._active |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_activeViews` · L78–78

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L78-L78)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.HashSet<object> Drilling.UI.Menu.Menus.CManualPowerStagePanel._activeViews |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Collections.Generic.HashSet<object> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 78 | new | resolved | System.Collections.Generic.HashSet<object>.HashSet(System.Collections.Generic.IEqualityComparer<object>?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(ReferenceEqualityComparer.Instance) |
| 78 | variable-initializer | 변수의 초기값을 지정합니다: _activeViews = new(ReferenceEqualityComparer.Instance) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_measurementRunning` · L79–79

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:79–79](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L79-L79)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._measurementRunning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_confirming` · L80–80

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:80–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L80-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._confirming |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_generation` · L81–81

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:81–81](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L81-L81)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualPowerStagePanel._generation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_reserved` · L82–82

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L82-L82)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._reserved |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sharedMoveRunning` · L83–83

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:83–83](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L83-L83)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._sharedMoveRunning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_isStepJogEnabled` · L84–84

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L84-L84)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._isStepJogEnabled |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_jogStepDistance` · L85–85

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel._jogStepDistance |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: _jogStepDistance = "0.100" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_jogStepSpeed` · L85–85

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L85-L85)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel._jogStepSpeed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 85 | variable-initializer | 변수의 초기값을 지정합니다: _jogStepSpeed = "5.000" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepJogRunning` · L86–86

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:86–86](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L86-L86)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel._stepJogRunning |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stepJogCancellation` · L87–87

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:87–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L87-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CManualPowerStagePanel._stepJogCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_motionMessage` · L88–88

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:88–88](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L88-L88)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel._motionMessage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 88 | variable-initializer | 변수의 초기값을 지정합니다: _motionMessage = "" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `PropertyChanged` · L89–89

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L89-L89)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Menu.Menus.CManualPowerStagePanel.PropertyChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.ComponentModel.PropertyChangedEventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Axes` · L90–90

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.CManualPowerStageAxis> Drilling.UI.Menu.Menus.CManualPowerStagePanel.Axes |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.CManualPowerStageAxis> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Axes` · L90–90

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:90–90](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L90-L90)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.CManualPowerStageAxis> Drilling.UI.Menu.Menus.CManualPowerStagePanel.Axes.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.CManualPowerStageAxis> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StopCommand` · L91–91

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopCommand |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_StopCommand` · L91–91

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:91–91](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L91-L91)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopCommand.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MoveAllowed` · L92–92

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool>? Drilling.UI.Menu.Menus.CManualPowerStagePanel.MoveAllowed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MoveAllowed` · L92–92

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<bool>? Drilling.UI.Menu.Menus.CManualPowerStagePanel.MoveAllowed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<bool>? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_MoveAllowed` · L92–92

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L92-L92)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.MoveAllowed.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<bool>? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Mode` · L93–93

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L93-L93)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.Mode |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 93 | switch-expression | 값별 결과식을 선택합니다: _connectionState switch { EN_COMM_STATE.Simulation => "SIMULATION", EN_COMM_STATE.Online => "MELSEC ONLINE", _ => "MELSEC OFFLINE" } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Mode"]
 N0["L93 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ModeBackground` · L94–99

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:94–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L94-L99)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Brush Drilling.UI.Menu.Menus.CManualPowerStagePanel.ModeBackground |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Brush |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 94 | switch-expression | 값별 결과식을 선택합니다: _connectionState switch { EN_COMM_STATE.Simulation => CStatusBrush.Simul, EN_COMM_STATE.Online => CStatusBrush.Online, _ => CStatusBrush.Offline } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ModeBackground"]
 N0["L94 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSimulation` · L100–100

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsSimulation |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanMove` · L101–103

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:101–103](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L101-L103)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanMove |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `JogInputGeneration` · L104–104

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:104–104](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L104-L104)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | int Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogInputGeneration |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | int |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanJog` · L105–105

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:105–105](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L105-L105)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanJog |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanStop` · L106–106

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:106–106](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L106-L106)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanStop |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanEdit` · L107–108

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:107–108](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L107-L108)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.CanEdit |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsStepJogEnabled` · L109–121

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:109–121](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L109-L121)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsStepJogEnabled |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_IsStepJogEnabled` · L111–111

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:111–111](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L111-L111)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsStepJogEnabled.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_IsStepJogEnabled` · L112–120

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:112–120](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L112-L120)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.IsStepJogEnabled.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | bool | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 116 | StopHoldJog | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopHoldJog() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:351 |
| 119 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 119 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 119 | nameof | unresolved | None |
| 119 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 114 | if | 조건에 따라 분기합니다: if (_isStepJogEnabled == value &#124;&#124; !CanEdit) |
| 114 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 116 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopHoldJog() |
| 117 | assignment | 값을 대상에 대입합니다: _isStepJogEnabled = value |
| 118 | assignment | 값을 대상에 대입합니다: _motionMessage = "" |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(JogHint)) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(JogHint) |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_IsStepJogEnabled"]
 N0["L114 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `JogStepDistance` · L122–126

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:122–126](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L122-L126)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepDistance |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_JogStepDistance` · L124–124

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:124–124](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L124-L124)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepDistance.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_JogStepDistance` · L125–125

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L125-L125)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepDistance.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 125 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 125 | assignment | 값을 대상에 대입합니다: _jogStepDistance = value |
| 125 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |
| 125 | if | 조건에 따라 분기합니다: if (!CanEdit &#124;&#124; _jogStepDistance == value) |
| 125 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_JogStepDistance"]
 N0["L125 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `JogStepSpeed` · L127–131

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:127–131](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L127-L131)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepSpeed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_JogStepSpeed` · L129–129

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:129–129](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L129-L129)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepSpeed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_JogStepSpeed` · L130–130

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L130-L130)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogStepSpeed.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 130 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 130 | assignment | 값을 대상에 대입합니다: _jogStepSpeed = value |
| 130 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |
| 130 | if | 조건에 따라 분기합니다: if (!CanEdit &#124;&#124; _jogStepSpeed == value) |
| 130 | return | 호출자에게 값 또는 제어를 반환합니다: return; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["set_JogStepSpeed"]
 N0["L130 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `JogHint` · L132–132

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:132–132](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L132-L132)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.JogHint |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 132 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsStepJogEnabled ? "One click = one relative move" : "SIM only - press and hold to jog" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `StatusText` · L133–142

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:133–142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L133-L142)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStagePanel.StatusText |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 133 | conditional-expression | 조건에 따라 결과식을 선택합니다: _connectionState == EN_COMM_STATE.Offline ? "MELSEC 연결 대기" : _stageMove?.IsStopping == true ? "STOPPING · 이동 신호 정리 대기" : _stepJogRunning ? "클릭 상대이동 · 이동/완료 확인 중" : _stageMove?.CanStop == true ? "Process Move · 허가/이동/완료 확인 중" : _me |
| 134 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stageMove?.IsStopping == true ? "STOPPING · 이동 신호 정리 대기" : _stepJogRunning ? "클릭 상대이동 · 이동/완료 확인 중" : _stageMove?.CanStop == true ? "Process Move · 허가/이동/완료 확인 중" : _measurementRunning ? "PowerMeasure 진행 중 · 수동 이동 차단" : _motionMe |
| 135 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stepJogRunning ? "클릭 상대이동 · 이동/완료 확인 중" : _stageMove?.CanStop == true ? "Process Move · 허가/이동/완료 확인 중" : _measurementRunning ? "PowerMeasure 진행 중 · 수동 이동 차단" : _motionMessage.Length > 0 ? _motionMessage : !IsSimulation ? (_stageM |
| 136 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stageMove?.CanStop == true ? "Process Move · 허가/이동/완료 확인 중" : _measurementRunning ? "PowerMeasure 진행 중 · 수동 이동 차단" : _motionMessage.Length > 0 ? _motionMessage : !IsSimulation ? (_stageMove is null ? "현재값 표시 · 실제 이동 연결 대기" : IsSt |
| 137 | conditional-expression | 조건에 따라 결과식을 선택합니다: _measurementRunning ? "PowerMeasure 진행 중 · 수동 이동 차단" : _motionMessage.Length > 0 ? _motionMessage : !IsSimulation ? (_stageMove is null ? "현재값 표시 · 실제 이동 연결 대기" : IsStepJogEnabled ? "MELSEC · 클릭 상대이동" : "MELSEC · ABS/REL 공통 Proces |
| 138 | conditional-expression | 조건에 따라 결과식을 선택합니다: _motionMessage.Length > 0 ? _motionMessage : !IsSimulation ? (_stageMove is null ? "현재값 표시 · 실제 이동 연결 대기" : IsStepJogEnabled ? "MELSEC · 클릭 상대이동" : "MELSEC · ABS/REL 공통 Process Move · 실제 연속 JOG 미지원") : _simulation.IsReserved ? "SI |
| 139 | conditional-expression | 조건에 따라 결과식을 선택합니다: _stageMove is null ? "현재값 표시 · 실제 이동 연결 대기" : IsStepJogEnabled ? "MELSEC · 클릭 상대이동" : "MELSEC · ABS/REL 공통 Process Move · 실제 연속 JOG 미지원" |
| 139 | conditional-expression | 조건에 따라 결과식을 선택합니다: !IsSimulation ? (_stageMove is null ? "현재값 표시 · 실제 이동 연결 대기" : IsStepJogEnabled ? "MELSEC · 클릭 상대이동" : "MELSEC · ABS/REL 공통 Process Move · 실제 연속 JOG 미지원") : _simulation.IsReserved ? "SIMULATION · MOF 진행 중" : IsStepJogEnabled ? "SI |
| 140 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsStepJogEnabled ? "MELSEC · 클릭 상대이동" : "MELSEC · ABS/REL 공통 Process Move · 실제 연속 JOG 미지원" |
| 141 | conditional-expression | 조건에 따라 결과식을 선택합니다: _simulation.IsReserved ? "SIMULATION · MOF 진행 중" : IsStepJogEnabled ? "SIMULATION · 클릭 상대이동" : "SIMULATION · JOG 속도 5 mm/sec" |
| 142 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsStepJogEnabled ? "SIMULATION · 클릭 상대이동" : "SIMULATION · JOG 속도 5 mm/sec" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L144–166

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:144–166](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L144-L166)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualPowerStagePanel.CManualPowerStagePanel(System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>>, System.Action<string>, System.Func<string, bool>, Drilling.Common.Motion.CManualStageMotionSimulation?, System.Func<Drilling.Common.Interface.EN_COMM_STATE>?, Drilling.UI.Menu.Menus.CManualStageMoveOperation?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| readCachedStatus | System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>> | None | False /  |
| warn | System.Action<string> | None | False /  |
| confirm | System.Func<string, bool> | None | False /  |
| simulation | Drilling.Common.Motion.CManualStageMotionSimulation? | None | True / null |
| readConnectionState | System.Func<Drilling.Common.Interface.EN_COMM_STATE>? | None | True / null |
| stageMove | Drilling.UI.Menu.Menus.CManualStageMoveOperation? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs#L89-L89) | new | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 157 | new | resolved | Drilling.Common.Motion.CManualStageMotionSimulation.CManualStageMotionSimulation(System.Func<double>?) · Drilling.Common/Motion/CMotionManager.cs:1204 |
| 160 | new | resolved | Drilling.UI.Menu.Menus.CManualPowerStageAxis.CManualPowerStageAxis(Drilling.UI.Menu.Menus.CManualPowerStagePanel, Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, string, string) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:399 |
| 160 | new | resolved | Drilling.UI.Menu.Menus.CManualPowerStageAxis.CManualPowerStageAxis(Drilling.UI.Menu.Menus.CManualPowerStagePanel, Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, string, string) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:399 |
| 161 | new | resolved | Drilling.UI.Menu.CButtonCommand.CButtonCommand(System.Action<object?>, System.Predicate<object?>?) · Drilling.UI/Menu/CButtonCommand.cs:9 |
| 161 | Stop | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Stop(bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:358 |
| 163 | new | unresolved | None |
| 163 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 164 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 165 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 155 | assignment | 값을 대상에 대입합니다: _readCachedStatus = readCachedStatus |
| 155 | assignment | 값을 대상에 대입합니다: _warn = warn |
| 155 | assignment | 값을 대상에 대입합니다: _confirm = confirm |
| 156 | assignment | 값을 대상에 대입합니다: _readConnectionState = readConnectionState ?? (() => EN_COMM_STATE.Offline) |
| 157 | assignment | 값을 대상에 대입합니다: _simulation = simulation ?? new() |
| 157 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 158 | assignment | 값을 대상에 대입합니다: _stageMove = stageMove |
| 159 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _stageMove.Changed += UpdateCommands |
| 159 | if | 조건에 따라 분기합니다: if (_stageMove is not null) |
| 160 | assignment | 값을 대상에 대입합니다: Axes = [new(this, EN_MANUAL_STAGE_AXIS.StageY, "Stage Y", "Stage Y"), new(this, EN_MANUAL_STAGE_AXIS.ReviewX, "Review X", "Review X")] |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(this, EN_MANUAL_STAGE_AXIS.StageY, "Stage Y", "Stage Y") |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(this, EN_MANUAL_STAGE_AXIS.ReviewX, "Review X", "Review X") |
| 161 | assignment | 값을 대상에 대입합니다: StopCommand = new(_ => Stop(includeSharedMove: true), _ => CanStop) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(_ => Stop(includeSharedMove: true), _ => CanStop) |
| 161 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stop(includeSharedMove: true) |
| 163 | assignment | 값을 대상에 대입합니다: _animation = new(DispatcherPriority.Background) { Interval = TimeSpan.FromMilliseconds(100) } |
| 163 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(100) |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(DispatcherPriority.Background) { Interval = TimeSpan.FromMilliseconds(100) } |
| 163 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(100) |
| 164 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 164 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: _animation.Tick += (_, _) => Refresh() |
| 165 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M[".ctor"]
 N0["L159 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetViewActive` · L170–175

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:170–175](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L170-L175)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetViewActive(object, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| view | object | None | False /  |
| active | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:35–35](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L35-L35) | .SetViewActive | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:47–47](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L47-L47) | .SetViewActive | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 172 | _activeViews.Add | resolved | bool System.Collections.Generic.HashSet<object>.Add(object) |
| 173 | _activeViews.Remove | resolved | bool System.Collections.Generic.HashSet<object>.Remove(object) |
| 174 | SetActive | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetActive(bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:177 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _activeViews.Add(view) |
| 172 | if | 조건에 따라 분기합니다: if (active) |
| 173 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _activeViews.Remove(view) |
| 173 | else | 앞 조건이 거짓인 경로입니다: else |
| 174 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SetActive(_activeViews.Count > 0) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetViewActive"]
 N0["L172 if"]
 M -->|포함| N0
 N1["L173 else"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetActive` · L177–189

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:177–189](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L177-L189)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetActive(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| active | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:174–174](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L174-L174) | SetActive | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:464–464](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L464-L464) | .StageMotion.SetActive | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:6303–6303](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L6303-L6303) | .StageMotion.SetActive | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:6495–6495](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L6495-L6495) | .StageMotion.SetActive | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 186 | _simulation.StopJog | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.StopJog() · Drilling.Common/Motion/CMotionManager.cs:1304 |
| 188 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |
| 188 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 179 | if | 조건에 따라 분기합니다: if (_active == active) |
| 179 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 180 | assignment | 값을 대상에 대입합니다: _active = active |
| 181 | if | 조건에 따라 분기합니다: if (!active) |
| 186 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.StopJog() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 188 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetActive"]
 N0["L179 if"]
 M -->|포함| N0
 N1["L181 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetMeasurementRunning` · L191–197

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:191–197](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L191-L197)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.SetMeasurementRunning(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| running | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs:211–211](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs#L211-L211) | StageMotion.SetMeasurementRunning | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 195 | Stop | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Stop(bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:358 |
| 196 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 193 | if | 조건에 따라 분기합니다: if (_measurementRunning == running) |
| 193 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 194 | assignment | 값을 대상에 대입합니다: _measurementRunning = running |
| 195 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stop() |
| 195 | if | 조건에 따라 분기합니다: if (running) |
| 196 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetMeasurementRunning"]
 N0["L193 if"]
 M -->|포함| N0
 N1["L195 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Refresh` · L199–223

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199–223](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L199-L223)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs:135–135](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerMeasurePanel.cs#L135-L135) | StageMotion.Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:164–164](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L164-L164) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:165–165](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L165-L165) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L188-L188) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:243–243](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L243-L243) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:256–256](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L256-L256) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L268-L268) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:275–275](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L275-L275) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:294–294](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L294-L294) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:298–298](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L298-L298) | Refresh | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L346-L346) | Refresh | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 202 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |
| 203 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |
| 204 | _readConnectionState | resolved · 동적 구현 선택 가능 | Drilling.Common.Interface.EN_COMM_STATE System.Func<Drilling.Common.Interface.EN_COMM_STATE>.Invoke() |
| 207 | Stop | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Stop(bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:358 |
| 208 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 208 | nameof | unresolved | None |
| 208 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 208 | nameof | unresolved | None |
| 208 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 208 | nameof | unresolved | None |
| 208 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |
| 210 | RefreshSimulation | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.RefreshSimulation() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:225 |
| 213 | axis.SetFeedback | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.SetFeedback(string, string, string, string, string, string) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:405 |
| 216 | _readCachedStatus | resolved · 동적 구현 선택 가능 | System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM> System.Func<System.Collections.Generic.IReadOnlyList<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>>.Invoke() |
| 219 | snapshot.FirstOrDefault | resolved | Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM? System.Collections.Generic.IEnumerable<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>.FirstOrDefault<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM>(System.Func<Drilling.UI.Menu.Menus.ST_MOTOR_STATUS_ITEM, bool>) |
| 220 | axis.SetFeedback | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.SetFeedback(string, string, string, string, string, string) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:405 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 201 | if | 조건에 따라 분기합니다: if (_sharedMoveRunning != (_stageMove?.CanStop == true)) |
| 202 | assignment | 값을 대상에 대입합니다: _sharedMoveRunning = _stageMove?.CanStop == true |
| 202 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 203 | assignment | 값을 대상에 대입합니다: _reserved = _simulation.IsReserved |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 203 | if | 조건에 따라 분기합니다: if (_reserved != _simulation.IsReserved) |
| 204 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _readConnectionState() |
| 204 | local-declaration | 지역 변수를 선언합니다: var connectionState = _readConnectionState(); |
| 204 | variable-initializer | 변수의 초기값을 지정합니다: connectionState = _readConnectionState() |
| 205 | if | 조건에 따라 분기합니다: if (connectionState != _connectionState) |
| 207 | assignment | 값을 대상에 대입합니다: _connectionState = connectionState |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stop() |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(Mode)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(Mode) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(ModeBackground)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(ModeBackground) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(IsSimulation)) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(IsSimulation) |
| 208 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSimulation() |
| 210 | if | 조건에 따라 분기합니다: if (IsSimulation) |
| 210 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 211 | if | 조건에 따라 분기합니다: if (_connectionState == EN_COMM_STATE.Offline) |
| 213 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.SetFeedback("—", "—", "—", "MELSEC 연결 안 됨", "MELSEC 연결 안 됨", "MELSEC 연결 안 됨") |
| 213 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in Axes) |
| 214 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _readCachedStatus() |
| 216 | local-declaration | 지역 변수를 선언합니다: var snapshot = _readCachedStatus(); |
| 216 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = _readCachedStatus() |
| 217 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in Axes) |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.FirstOrDefault(item => item.Name == axis.SnapshotName) |
| 219 | local-declaration | 지역 변수를 선언합니다: var value = snapshot.FirstOrDefault(item => item.Name == axis.SnapshotName); |
| 219 | variable-initializer | 변수의 초기값을 지정합니다: value = snapshot.FirstOrDefault(item => item.Name == axis.SnapshotName) |
| 220 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.SetFeedback(value?.Position ?? "—", value?.FPosition ?? "—", value?.Speed ?? "—", value?.PositionMessage ?? "현재 위치 미설정", value?.FPositionMessage ?? "현재 위치(FPos) 미설정", value?.SpeedMessage ?? "현재 속도 미설정") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Refresh"]
 N0["L201 if"]
 M -->|포함| N0
 N1["L203 if"]
 M -->|포함| N1
 N2["L205 if"]
 M -->|포함| N2
 N3["L210 if"]
 M -->|포함| N3
 N4["L211 if"]
 M -->|포함| N4
 N5["L213 foreach"]
 N4 -->|포함| N5
 N6["L217 foreach"]
 M -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RefreshSimulation` · L225–238

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:225–238](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L225-L238)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.RefreshSimulation() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:210–210](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L210-L210) | RefreshSimulation | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:284–284](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L284-L284) | RefreshSimulation | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:355–355](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L355-L355) | RefreshSimulation | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L366-L366) | RefreshSimulation | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 227 | _animation.Stop | unresolved | None |
| 228 | _simulation.GetSnapshot | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> Drilling.Common.Motion.CManualStageMotionSimulation.GetSnapshot() · Drilling.Common/Motion/CMotionManager.cs:1236 |
| 231 | snapshot.Single | resolved | Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>.Single<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>(System.Func<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS, bool>) |
| 233 | value.Position.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 234 | axis.SetFeedback | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.SetFeedback(string, string, string, string, string, string) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:405 |
| 234 | value.Speed.ToString | resolved | string double.ToString(string?, System.IFormatProvider?) |
| 237 | snapshot.All | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>.All<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>(System.Func<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS, bool>) |
| 237 | _animation.Stop | unresolved | None |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _animation.Stop() |
| 227 | if | 조건에 따라 분기합니다: if (!IsSimulation) |
| 227 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 228 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.GetSnapshot() |
| 228 | local-declaration | 지역 변수를 선언합니다: var snapshot = _simulation.GetSnapshot(); |
| 228 | variable-initializer | 변수의 초기값을 지정합니다: snapshot = _simulation.GetSnapshot() |
| 229 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in Axes) |
| 231 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.Single(item => item.Axis == axis.Axis) |
| 231 | local-declaration | 지역 변수를 선언합니다: var value = snapshot.Single(item => item.Axis == axis.Axis); |
| 231 | variable-initializer | 변수의 초기값을 지정합니다: value = snapshot.Single(item => item.Axis == axis.Axis) |
| 233 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Position.ToString("F3", CultureInfo.InvariantCulture) |
| 233 | local-declaration | 지역 변수를 선언합니다: var position = value.Position.ToString("F3", CultureInfo.InvariantCulture); |
| 233 | variable-initializer | 변수의 초기값을 지정합니다: position = value.Position.ToString("F3", CultureInfo.InvariantCulture) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: value.Speed.ToString("F3", CultureInfo.InvariantCulture) |
| 234 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.SetFeedback(position, position, value.Speed.ToString("F3", CultureInfo.InvariantCulture), "시뮬레이션 위치 (실장비 값 아님)", "시뮬레이션 위치 (실장비 값 아님)", "시뮬레이션 속도 (실장비 값 아님)") |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: snapshot.All(axis => axis.Speed == 0) |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _animation.Stop() |
| 237 | if | 조건에 따라 분기합니다: if (snapshot.All(axis => axis.Speed == 0) && _stageMove?.IsRunning != true) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RefreshSimulation"]
 N0["L227 if"]
 M -->|포함| N0
 N1["L229 foreach"]
 M -->|포함| N1
 N2["L237 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Move` · L240–269

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:240–269](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L240-L269)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualPowerStagePanel.Move(Drilling.UI.Menu.Menus.CManualPowerStageAxis, bool) |
| 접근/수식자 | Internal / internal, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| axis | Drilling.UI.Menu.Menus.CManualPowerStageAxis | None | False /  |
| relative | bool | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:402–402](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L402-L402) | panel.Move | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:403–403](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L403-L403) | panel.Move | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 242 | .Invoke | resolved · 동적 구현 선택 가능 | bool System.Func<bool>.Invoke() |
| 243 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 246 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 246 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 247 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 249 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 249 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 250 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 252 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |
| 254 | _confirm | resolved · 동적 구현 선택 가능 | bool System.Func<string, bool>.Invoke(string) |
| 255 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |
| 256 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 257 | .Invoke | resolved · 동적 구현 선택 가능 | bool System.Func<bool>.Invoke() |
| 261 | _animation.Start | unresolved | None |
| 262 | _stageMove.Move | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:24 |
| 263 | _simulation.Move | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) · Drilling.Common/Motion/CMotionManager.cs:1245 |
| 267 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 268 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 268 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 242 | if | 조건에 따라 분기합니다: if (MoveAllowed?.Invoke() == false) |
| 242 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 243 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 244 | if | 조건에 따라 분기합니다: if (!CanMove) |
| 244 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 245 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? axis.Relative : axis.Absolute |
| 245 | local-declaration | 지역 변수를 선언합니다: var text = relative ? axis.Relative : axis.Absolute; |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: text = relative ? axis.Relative : axis.Absolute |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) |
| 246 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(value) |
| 246 | if | 조건에 따라 분기합니다: if (!double.TryParse(text, NumberStyles.Float, CultureInfo.InvariantCulture, out var value) &#124;&#124; !double.IsFinite(value)) |
| 247 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn($"{axis.Name}: 올바른 이동값을 입력해 주세요.") |
| 247 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 248 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? axis.RelativeSpeed : axis.AbsoluteSpeed |
| 248 | local-declaration | 지역 변수를 선언합니다: var speedText = relative ? axis.RelativeSpeed : axis.AbsoluteSpeed; |
| 248 | variable-initializer | 변수의 초기값을 지정합니다: speedText = relative ? axis.RelativeSpeed : axis.AbsoluteSpeed |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(speedText, NumberStyles.Float, CultureInfo.InvariantCulture, out var speed) |
| 249 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 249 | if | 조건에 따라 분기합니다: if (!double.TryParse(speedText, NumberStyles.Float, CultureInfo.InvariantCulture, out var speed) &#124;&#124; !double.IsFinite(speed) &#124;&#124; speed <= 0) |
| 250 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn($"{axis.Name}: 이동 속도는 0보다 큰 숫자로 입력해 주세요. (mm/sec)") |
| 250 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 251 | local-declaration | 지역 변수를 선언합니다: var generation = _generation; |
| 251 | variable-initializer | 변수의 초기값을 지정합니다: generation = _generation |
| 252 | assignment | 값을 대상에 대입합니다: _confirming = true |
| 252 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 253 | local-declaration | 지역 변수를 선언합니다: bool accepted; |
| 254 | assignment | 값을 대상에 대입합니다: accepted = _confirm($"[{(IsSimulation ? "SIMULATION" : "MELSEC REAL")}] {axis.Name}\n{(relative ? "REL 이동 거리" : "ABS 목표 위치")}: {value:G} mm\n이동 속도: {speed:G} mm/sec\n\n이동하시겠습니까?") |
| 254 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _confirm($"[{(IsSimulation ? "SIMULATION" : "MELSEC REAL")}] {axis.Name}\n{(relative ? "REL 이동 거리" : "ABS 목표 위치")}: {value:G} mm\n이동 속도: {speed:G} mm/sec\n\n이동하시겠습니까?") |
| 254 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsSimulation ? "SIMULATION" : "MELSEC REAL" |
| 254 | conditional-expression | 조건에 따라 결과식을 선택합니다: relative ? "REL 이동 거리" : "ABS 목표 위치" |
| 254 | try | 예외 처리 범위입니다: try |
| 255 | assignment | 값을 대상에 대입합니다: _confirming = false |
| 255 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 255 | finally | 종료 정리 구간입니다: finally |
| 256 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 257 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 257 | if | 조건에 따라 분기합니다: if (!accepted &#124;&#124; !CanMove &#124;&#124; generation != _generation &#124;&#124; MoveAllowed?.Invoke() == false) |
| 257 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 258 | try | 예외 처리 범위입니다: try |
| 260 | assignment | 값을 대상에 대입합니다: _motionMessage = "" |
| 261 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _animation.Start() |
| 261 | if | 조건에 따라 분기합니다: if (IsSimulation) |
| 262 | await | 비동기 완료를 기다립니다: await _stageMove.Move(axis.Axis, value, relative, speed) |
| 262 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _stageMove.Move(axis.Axis, value, relative, speed) |
| 262 | if | 조건에 따라 분기합니다: if (_stageMove is not null) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.Move(axis.Axis, value, relative, speed) |
| 263 | else | 앞 조건이 거짓인 경로입니다: else |
| 264 | assignment | 값을 대상에 대입합니다: _motionMessage = IsSimulation ? "SIMULATION · 이동 완료" : "MELSEC · 이동 완료" |
| 264 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsSimulation ? "SIMULATION · 이동 완료" : "MELSEC · 이동 완료" |
| 266 | assignment | 값을 대상에 대입합니다: _motionMessage = "이동 중지 · 공통 시퀀스 정리 상태를 확인하세요." |
| 266 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 267 | assignment | 값을 대상에 대입합니다: _motionMessage = error.Message |
| 267 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn(error.Message) |
| 267 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 268 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 268 | finally | 종료 정리 구간입니다: finally |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Move"]
 N0["L242 if"]
 M -->|포함| N0
 N1["L244 if"]
 M -->|포함| N1
 N2["L246 if"]
 M -->|포함| N2
 N3["L249 if"]
 M -->|포함| N3
 N4["L254 try"]
 M -->|포함| N4
 N5["L255 finally"]
 N4 -->|포함| N5
 N6["L257 if"]
 M -->|포함| N6
 N7["L258 try"]
 M -->|포함| N7
 N8["L261 if"]
 N7 -->|포함| N8
 N9["L262 if"]
 N7 -->|포함| N9
 N10["L263 else"]
 N9 -->|포함| N10
 N11["L266 catch"]
 N7 -->|포함| N11
 N12["L267 catch"]
 N7 -->|포함| N12
 N13["L268 finally"]
 N7 -->|포함| N13
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartJog` · L271–286

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:271–286](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L271-L286)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CManualPowerStagePanel.StartJog(string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| direction | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 274 | .Invoke | resolved · 동적 구현 선택 가능 | bool System.Func<bool>.Invoke() |
| 275 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 284 | _simulation.StartJog | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.StartJog(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, int) · Drilling.Common/Motion/CMotionManager.cs:1270 |
| 284 | _animation.Start | unresolved | None |
| 284 | RefreshSimulation | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.RefreshSimulation() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:225 |
| 285 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 273 | if | 조건에 따라 분기합니다: if (IsStepJogEnabled) |
| 273 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 274 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 274 | if | 조건에 따라 분기합니다: if (MoveAllowed?.Invoke() == false) |
| 274 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 275 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 276 | if | 조건에 따라 분기합니다: if (!CanJog) |
| 276 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 277 | local-declaration | 지역 변수를 선언합니다: var target = direction switch { "Y+" => (EN_MANUAL_STAGE_AXIS.StageY, 1), "Y-" => (EN_MANUAL_STAGE_AXIS.StageY, -1), "X-" => (EN_MANUAL_STAGE_AXIS.ReviewX, -1), "X+" => (EN_MANUAL_STAGE_AXIS.ReviewX, 1), _ => (EN_MANUAL_STAGE_AXIS |
| 277 | switch-expression | 값별 결과식을 선택합니다: direction switch { "Y+" => (EN_MANUAL_STAGE_AXIS.StageY, 1), "Y-" => (EN_MANUAL_STAGE_AXIS.StageY, -1), "X-" => (EN_MANUAL_STAGE_AXIS.ReviewX, -1), "X+" => (EN_MANUAL_STAGE_AXIS.ReviewX, 1), _ => (EN_MANUAL_STAGE_AXIS.StageY, 0) } |
| 277 | variable-initializer | 변수의 초기값을 지정합니다: target = direction switch { "Y+" => (EN_MANUAL_STAGE_AXIS.StageY, 1), "Y-" => (EN_MANUAL_STAGE_AXIS.StageY, -1), "X-" => (EN_MANUAL_STAGE_AXIS.ReviewX, -1), "X+" => (EN_MANUAL_STAGE_AXIS.ReviewX, 1), _ => (EN_MANUAL_STAGE_AXIS.Sta |
| 283 | if | 조건에 따라 분기합니다: if (target.Item2 == 0) |
| 283 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.StartJog(target.Item1, target.Item2) |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _animation.Start() |
| 284 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSimulation() |
| 284 | return | 호출자에게 값 또는 제어를 반환합니다: return true; |
| 284 | try | 예외 처리 범위입니다: try |
| 285 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn(error.Message) |
| 285 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 285 | return | 호출자에게 값 또는 제어를 반환합니다: return false; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StartJog"]
 N0["L273 if"]
 M -->|포함| N0
 N1["L274 if"]
 M -->|포함| N1
 N2["L276 if"]
 M -->|포함| N2
 N3["L277 switch-expression"]
 M -->|포함| N3
 N4["L283 if"]
 M -->|포함| N4
 N5["L284 try"]
 M -->|포함| N5
 N6["L285 catch"]
 N5 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StepJogAsync` · L288–349

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:288–349](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L288-L349)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualPowerStagePanel.StepJogAsync(string) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| direction | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 294 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 296 | .Invoke | resolved · 동적 구현 선택 가능 | bool System.Func<bool>.Invoke() |
| 298 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 306 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 307 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 308 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 309 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 310 | double.TryParse | resolved | bool double.TryParse(string?, System.Globalization.NumberStyles, System.IFormatProvider?, out double) |
| 311 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 312 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 316 | new | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 318 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |
| 320 | cancellation.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 321 | _animation.Start | unresolved | None |
| 325 | _stageMove.Move | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualStageMoveOperation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:24 |
| 329 | _simulation.Move | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Move(Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, double, bool, double) · Drilling.Common/Motion/CMotionManager.cs:1245 |
| 331 | _simulation.GetSnapshot().Any | resolved | bool System.Collections.Generic.IEnumerable<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>.Any<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS>(System.Func<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS, bool>) |
| 331 | _simulation.GetSnapshot | resolved | System.Collections.Generic.IReadOnlyList<Drilling.Common.Motion.ST_MANUAL_STAGE_SIMULATION_AXIS> Drilling.Common.Motion.CManualStageMotionSimulation.GetSnapshot() · Drilling.Common/Motion/CMotionManager.cs:1236 |
| 332 | Task.Delay | resolved | System.Threading.Tasks.Task System.Threading.Tasks.Task.Delay(int, System.Threading.CancellationToken) |
| 334 | cancellation.Token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 338 | _warn | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 345 | cancellation.Dispose | resolved | void System.Threading.CancellationTokenSource.Dispose() |
| 346 | Refresh | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Refresh() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:199 |
| 346 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 290 | if | 조건에 따라 분기합니다: if (!IsStepJogEnabled &#124;&#124; _stepJogRunning) |
| 290 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 291 | local-declaration | 지역 변수를 선언합니다: CancellationTokenSource? cancellation = null; |
| 291 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = null |
| 292 | try | 예외 처리 범위입니다: try |
| 294 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 295 | local-declaration | 지역 변수를 선언합니다: var generation = _generation; |
| 295 | variable-initializer | 변수의 초기값을 지정합니다: generation = _generation |
| 296 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke() |
| 296 | if | 조건에 따라 분기합니다: if (!IsStepJogEnabled &#124;&#124; !CanMove &#124;&#124; MoveAllowed?.Invoke() == false) |
| 296 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 298 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 299 | if | 조건에 따라 분기합니다: if (!IsStepJogEnabled &#124;&#124; !CanMove &#124;&#124; generation != _generation) |
| 299 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 300 | local-declaration | 지역 변수를 선언합니다: var target = direction switch { "Y+" => (EN_MANUAL_STAGE_AXIS.StageY, 1), "Y-" => (EN_MANUAL_STAGE_AXIS.StageY, -1), "X-" => (EN_MANUAL_STAGE_AXIS.ReviewX, -1), "X+" => (EN_MANUAL_STAGE_AXIS.ReviewX, 1), _ => (EN_MANUAL_STAGE_AXIS |
| 300 | switch-expression | 값별 결과식을 선택합니다: direction switch { "Y+" => (EN_MANUAL_STAGE_AXIS.StageY, 1), "Y-" => (EN_MANUAL_STAGE_AXIS.StageY, -1), "X-" => (EN_MANUAL_STAGE_AXIS.ReviewX, -1), "X+" => (EN_MANUAL_STAGE_AXIS.ReviewX, 1), _ => (EN_MANUAL_STAGE_AXIS.StageY, 0) } |
| 300 | variable-initializer | 변수의 초기값을 지정합니다: target = direction switch { "Y+" => (EN_MANUAL_STAGE_AXIS.StageY, 1), "Y-" => (EN_MANUAL_STAGE_AXIS.StageY, -1), "X-" => (EN_MANUAL_STAGE_AXIS.ReviewX, -1), "X+" => (EN_MANUAL_STAGE_AXIS.ReviewX, 1), _ => (EN_MANUAL_STAGE_AXIS.Sta |
| 306 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn("JOG 이동 방향을 확인해 주세요.") |
| 306 | if | 조건에 따라 분기합니다: if (target.Item2 == 0) |
| 306 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 307 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(JogStepDistance, NumberStyles.Float, CultureInfo.InvariantCulture, out var distance) |
| 307 | if | 조건에 따라 분기합니다: if (!double.TryParse(JogStepDistance, NumberStyles.Float, CultureInfo.InvariantCulture, out var distance) &#124;&#124; !double.IsFinite(distance) &#124;&#124; distance <= 0) |
| 308 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(distance) |
| 309 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn("클릭 이동 거리는 0보다 큰 숫자로 입력해 주세요. (mm)") |
| 309 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 310 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.TryParse(JogStepSpeed, NumberStyles.Float, CultureInfo.InvariantCulture, out var speed) |
| 310 | if | 조건에 따라 분기합니다: if (!double.TryParse(JogStepSpeed, NumberStyles.Float, CultureInfo.InvariantCulture, out var speed) &#124;&#124; !double.IsFinite(speed) &#124;&#124; speed <= 0) |
| 311 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(speed) |
| 312 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn("클릭 이동 속도는 0보다 큰 숫자로 입력해 주세요. (mm/sec)") |
| 312 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 315 | assignment | 값을 대상에 대입합니다: _stepJogRunning = true |
| 316 | assignment | 값을 대상에 대입합니다: _stepJogCancellation = cancellation = new() |
| 316 | assignment | 값을 대상에 대입합니다: cancellation = new() |
| 316 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new() |
| 317 | assignment | 값을 대상에 대입합니다: _motionMessage = "" |
| 318 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |
| 320 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Token.ThrowIfCancellationRequested() |
| 321 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _animation.Start() |
| 321 | if | 조건에 따라 분기합니다: if (IsSimulation) |
| 322 | if | 조건에 따라 분기합니다: if (_stageMove is not null) |
| 325 | await | 비동기 완료를 기다립니다: await _stageMove.Move(target.Item1, target.Item2 * distance, relative: true, speed) |
| 325 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _stageMove.Move(target.Item1, target.Item2 * distance, relative: true, speed) |
| 327 | else | 앞 조건이 거짓인 경로입니다: else |
| 329 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.Move(target.Item1, target.Item2 * distance, relative: true, speed) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.GetSnapshot().Any(axis => axis.Axis == target.Item1 && axis.IsMoving) |
| 331 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.GetSnapshot() |
| 331 | while | 조건을 먼저 확인하며 반복합니다: while (_simulation.GetSnapshot().Any(axis => axis.Axis == target.Item1 && axis.IsMoving)) |
| 332 | await | 비동기 완료를 기다립니다: await Task.Delay(20, cancellation.Token) |
| 332 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Delay(20, cancellation.Token) |
| 334 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Token.ThrowIfCancellationRequested() |
| 335 | assignment | 값을 대상에 대입합니다: _motionMessage = IsSimulation ? "SIMULATION · 클릭 이동 완료" : "MELSEC · 클릭 이동 완료" |
| 335 | conditional-expression | 조건에 따라 결과식을 선택합니다: IsSimulation ? "SIMULATION · 클릭 이동 완료" : "MELSEC · 클릭 이동 완료" |
| 337 | assignment | 값을 대상에 대입합니다: _motionMessage = "이동 중지 · 공통 시퀀스 정리 상태를 확인하세요." |
| 337 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) |
| 338 | assignment | 값을 대상에 대입합니다: _motionMessage = error.Message |
| 338 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warn(error.Message) |
| 338 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 339 | finally | 종료 정리 구간입니다: finally |
| 341 | if | 조건에 따라 분기합니다: if (cancellation is not null) |
| 343 | assignment | 값을 대상에 대입합니다: _stepJogCancellation = null |
| 344 | assignment | 값을 대상에 대입합니다: _stepJogRunning = false |
| 345 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Dispose() |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Refresh() |
| 346 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StepJogAsync"]
 N0["L290 if"]
 M -->|포함| N0
 N1["L292 try"]
 M -->|포함| N1
 N2["L296 if"]
 N1 -->|포함| N2
 N3["L299 if"]
 N1 -->|포함| N3
 N4["L300 switch-expression"]
 N1 -->|포함| N4
 N5["L306 if"]
 N1 -->|포함| N5
 N6["L307 if"]
 N1 -->|포함| N6
 N7["L310 if"]
 N1 -->|포함| N7
 N8["L321 if"]
 N1 -->|포함| N8
 N9["L322 if"]
 N1 -->|포함| N9
 N10["L327 else"]
 N9 -->|포함| N10
 N11["L331 while"]
 N10 -->|포함| N11
 N12["L337 catch"]
 N1 -->|포함| N12
 N13["L338 catch"]
 N1 -->|포함| N13
 N14["L339 finally"]
 N1 -->|포함| N14
 N15["L341 if"]
 N14 -->|포함| N15
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopHoldJog` · L351–356

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:351–356](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L351-L356)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.StopHoldJog() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:116–116](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L116-L116) | StopHoldJog | False |
| [Drilling.UI/Views/CManualPowerStageView.xaml.cs:186–186](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Views/CManualPowerStageView.xaml.cs#L186-L186) | .StopHoldJog | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 354 | _simulation.StopJog | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.StopJog() · Drilling.Common/Motion/CMotionManager.cs:1304 |
| 355 | RefreshSimulation | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.RefreshSimulation() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:225 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 354 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.StopJog() |
| 355 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSimulation() |
| 355 | if | 조건에 따라 분기합니다: if (IsSimulation) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopHoldJog"]
 N0["L355 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Stop` · L358–368

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:358–368](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L358-L368)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Stop(bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| includeSharedMove | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:161–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L161-L161) | Stop | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:195–195](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L195-L195) | Stop | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:207–207](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L207-L207) | Stop | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:463–463](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L463-L463) | .StageMotion.Stop | False |
| [Drilling.UI/Menu/Menus/CMenuManual.cs:6451–6451](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuManual.cs#L6451-L6451) | .StageMotion.Stop | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 361 | .Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 363 | .Stop | resolved | void Drilling.UI.Menu.Menus.CManualStageMoveOperation.Stop(bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:64 |
| 364 | _simulation.Stop | resolved | void Drilling.Common.Motion.CManualStageMotionSimulation.Stop() · Drilling.Common/Motion/CMotionManager.cs:1290 |
| 365 | _animation.Stop | unresolved | None |
| 366 | RefreshSimulation | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.RefreshSimulation() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:225 |
| 367 | UpdateCommands | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 361 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Cancel() |
| 361 | try | 예외 처리 범위입니다: try |
| 362 | catch | 지정 예외를 처리합니다: catch (ObjectDisposedException) |
| 363 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Stop(includeSharedMove) |
| 364 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _simulation.Stop() |
| 364 | if | 조건에 따라 분기합니다: if (_stageMove?.IsRunning != true && !_simulation.IsReserved) |
| 365 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _animation.Stop() |
| 366 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RefreshSimulation() |
| 366 | if | 조건에 따라 분기합니다: if (IsSimulation) |
| 367 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: UpdateCommands() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Stop"]
 N0["L361 try"]
 M -->|포함| N0
 N1["L362 catch"]
 N0 -->|포함| N1
 N2["L364 if"]
 M -->|포함| N2
 N3["L366 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `UpdateCommands` · L370–375

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:370–375](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L370-L375)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.UpdateCommands() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L119-L119) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:188–188](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L188-L188) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:196–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L196-L196) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:202–202](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L202-L202) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:203–203](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L203-L203) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L208-L208) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:252–252](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L252-L252) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:255–255](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L255-L255) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:268–268](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L268-L268) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:318–318](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L318-L318) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:346–346](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L346-L346) | UpdateCommands | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:367–367](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L367-L367) | UpdateCommands | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 372 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 372 | nameof | unresolved | None |
| 372 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 372 | nameof | unresolved | None |
| 372 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 372 | nameof | unresolved | None |
| 372 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 372 | nameof | unresolved | None |
| 372 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376 |
| 372 | nameof | unresolved | None |
| 373 | axis.AbsoluteCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |
| 373 | axis.RelativeCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |
| 374 | StopCommand.NotifyCanExecuteChanged | resolved | void Drilling.UI.Menu.CButtonCommand.NotifyCanExecuteChanged() · Drilling.UI/Menu/CButtonCommand.cs:24 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(CanMove)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(CanMove) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(CanJog)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(CanJog) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(CanStop)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(CanStop) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(CanEdit)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(CanEdit) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(nameof(StatusText)) |
| 372 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(StatusText) |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.AbsoluteCommand.NotifyCanExecuteChanged() |
| 373 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: axis.RelativeCommand.NotifyCanExecuteChanged() |
| 373 | foreach | 컬렉션 요소를 순회합니다: foreach (var axis in Axes) |
| 374 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: StopCommand.NotifyCanExecuteChanged() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["UpdateCommands"]
 N0["L373 foreach"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Notify` · L376–376

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L376-L376)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStagePanel.Notify(string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:2795:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L119-L119) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L119-L119) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:125–125](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L125-L125) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:130–130](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L130-L130) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L208-L208) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L208-L208) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:208–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L208-L208) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L372-L372) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L372-L372) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L372-L372) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L372-L372) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L372-L372) | Notify | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 376 | .Invoke | resolved · 동적 구현 선택 가능 | void System.ComponentModel.PropertyChangedEventHandler.Invoke(object?, System.ComponentModel.PropertyChangedEventArgs) |
| 376 | new | resolved | System.ComponentModel.PropertyChangedEventArgs.PropertyChangedEventArgs(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(name)) |
| 376 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_absolute` · L381–381

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L381-L381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._absolute |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: _absolute = "0.000" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_relative` · L381–381

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:381–381](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L381-L381)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._relative |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 381 | variable-initializer | 변수의 초기값을 지정합니다: _relative = "0.000" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_absoluteSpeed` · L382–382

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L382-L382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._absoluteSpeed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: _absoluteSpeed = "5.000" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_relativeSpeed` · L382–382

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:382–382](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L382-L382)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis._relativeSpeed |
| 접근/수식자 | Private / private |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 382 | variable-initializer | 변수의 초기값을 지정합니다: _relativeSpeed = "5.000" |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `PropertyChanged` · L383–383

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:383–383](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L383-L383)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.ComponentModel.PropertyChangedEventHandler? Drilling.UI.Menu.Menus.CManualPowerStageAxis.PropertyChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.ComponentModel.PropertyChangedEventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Axis` · L384–384

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L384-L384)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS Drilling.UI.Menu.Menus.CManualPowerStageAxis.Axis |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Axis` · L384–384

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:384–384](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L384-L384)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS Drilling.UI.Menu.Menus.CManualPowerStageAxis.Axis.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Name` · L385–385

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L385-L385)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Name |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Name` · L385–385

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:385–385](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L385-L385)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Name.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SnapshotName` · L386–386

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L386-L386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SnapshotName |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SnapshotName` · L386–386

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:386–386](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L386-L386)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SnapshotName.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Absolute` · L387–387

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L387-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Absolute |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Absolute` · L387–387

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L387-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Absolute.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Absolute` · L387–387

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L387-L387)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Absolute.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 387 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:411 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 387 | assignment | 값을 대상에 대입합니다: _absolute = value |
| 387 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Relative` · L388–388

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L388-L388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Relative |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Relative` · L388–388

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L388-L388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Relative.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Relative` · L388–388

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L388-L388)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Relative.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 388 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:411 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 388 | assignment | 값을 대상에 대입합니다: _relative = value |
| 388 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AbsoluteSpeed` · L389–389

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L389-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteSpeed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AbsoluteSpeed` · L389–389

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L389-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteSpeed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_AbsoluteSpeed` · L389–389

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L389-L389)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteSpeed.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 389 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:411 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 389 | assignment | 값을 대상에 대입합니다: _absoluteSpeed = value |
| 389 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RelativeSpeed` · L390–390

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L390-L390)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeSpeed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RelativeSpeed` · L390–390

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L390-L390)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeSpeed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_RelativeSpeed` · L390–390

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L390-L390)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeSpeed.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 390 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:411 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 390 | assignment | 값을 대상에 대입합니다: _relativeSpeed = value |
| 390 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Position` · L391–391

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:391–391](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L391-L391)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Position |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Position` · L391–391

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:391–391](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L391-L391)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Position.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Position` · L391–391

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:391–391](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L391-L391)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Position.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FPosition` · L392–392

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L392-L392)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPosition |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FPosition` · L392–392

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L392-L392)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPosition.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FPosition` · L392–392

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:392–392](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L392-L392)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPosition.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Speed` · L393–393

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L393-L393)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Speed |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_Speed` · L393–393

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L393-L393)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.Speed.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_Speed` · L393–393

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:393–393](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L393-L393)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Speed.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `PositionMessage` · L394–394

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:394–394](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L394-L394)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.PositionMessage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_PositionMessage` · L394–394

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:394–394](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L394-L394)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.PositionMessage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_PositionMessage` · L394–394

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:394–394](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L394-L394)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.PositionMessage.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `FPositionMessage` · L395–395

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L395-L395)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPositionMessage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_FPositionMessage` · L395–395

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L395-L395)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPositionMessage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_FPositionMessage` · L395–395

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:395–395](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L395-L395)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.FPositionMessage.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SpeedMessage` · L396–396

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L396-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SpeedMessage |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SpeedMessage` · L396–396

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L396-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.Menu.Menus.CManualPowerStageAxis.SpeedMessage.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SpeedMessage` · L396–396

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:396–396](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L396-L396)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.SpeedMessage.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `AbsoluteCommand` · L397–397

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L397-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteCommand |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_AbsoluteCommand` · L397–397

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:397–397](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L397-L397)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.AbsoluteCommand.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `RelativeCommand` · L398–398

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:398–398](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L398-L398)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeCommand |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_RelativeCommand` · L398–398

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:398–398](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L398-L398)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.CButtonCommand Drilling.UI.Menu.Menus.CManualPowerStageAxis.RelativeCommand.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.CButtonCommand |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### ConstructorDeclaration `.ctor` · L399–404

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:399–404](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L399-L404)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualPowerStageAxis.CManualPowerStageAxis(Drilling.UI.Menu.Menus.CManualPowerStagePanel, Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS, string, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| panel | Drilling.UI.Menu.Menus.CManualPowerStagePanel | None | False /  |
| axis | Drilling.Common.Motion.EN_MANUAL_STAGE_AXIS | None | False /  |
| name | string | None | False /  |
| snapshotName | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L160-L160) | new | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:160–160](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L160-L160) | new | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 402 | new | resolved | Drilling.UI.Menu.CButtonCommand.CButtonCommand(System.Action<object?>, System.Predicate<object?>?) · Drilling.UI/Menu/CButtonCommand.cs:9 |
| 402 | panel.Move | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualPowerStagePanel.Move(Drilling.UI.Menu.Menus.CManualPowerStageAxis, bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:240 |
| 403 | new | resolved | Drilling.UI.Menu.CButtonCommand.CButtonCommand(System.Action<object?>, System.Predicate<object?>?) · Drilling.UI/Menu/CButtonCommand.cs:9 |
| 403 | panel.Move | resolved | System.Threading.Tasks.Task Drilling.UI.Menu.Menus.CManualPowerStagePanel.Move(Drilling.UI.Menu.Menus.CManualPowerStageAxis, bool) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:240 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 401 | assignment | 값을 대상에 대입합니다: Axis = axis |
| 401 | assignment | 값을 대상에 대입합니다: Name = name |
| 401 | assignment | 값을 대상에 대입합니다: SnapshotName = snapshotName |
| 402 | assignment | 값을 대상에 대입합니다: AbsoluteCommand = new(async _ => await panel.Move(this, false), _ => panel.CanMove) |
| 402 | await | 비동기 완료를 기다립니다: await panel.Move(this, false) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(async _ => await panel.Move(this, false), _ => panel.CanMove) |
| 402 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Move(this, false) |
| 403 | assignment | 값을 대상에 대입합니다: RelativeCommand = new(async _ => await panel.Move(this, true), _ => panel.CanMove) |
| 403 | await | 비동기 완료를 기다립니다: await panel.Move(this, true) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(async _ => await panel.Move(this, true), _ => panel.CanMove) |
| 403 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: panel.Move(this, true) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `SetFeedback` · L405–410

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:405–410](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L405-L410)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.SetFeedback(string, string, string, string, string, string) |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| position | string | None | False /  |
| fPosition | string | None | False /  |
| speed | string | None | False /  |
| positionMessage | string | None | False /  |
| fPositionMessage | string | None | False /  |
| speedMessage | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:213–213](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L213-L213) | axis.SetFeedback | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:220–221](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L220-L221) | axis.SetFeedback | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:234–235](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L234-L235) | axis.SetFeedback | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 409 | nameof | unresolved | None |
| 409 | nameof | unresolved | None |
| 409 | nameof | unresolved | None |
| 409 | nameof | unresolved | None |
| 409 | nameof | unresolved | None |
| 409 | nameof | unresolved | None |
| 409 | Notify | resolved | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Notify(string?) · Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:411 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 407 | if | 조건에 따라 분기합니다: if (Position == position && FPosition == fPosition && Speed == speed && PositionMessage == positionMessage && FPositionMessage == fPositionMessage && SpeedMessage == speedMessage) |
| 407 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 408 | assignment | 값을 대상에 대입합니다: Position = position |
| 408 | assignment | 값을 대상에 대입합니다: FPosition = fPosition |
| 408 | assignment | 값을 대상에 대입합니다: Speed = speed |
| 408 | assignment | 값을 대상에 대입합니다: PositionMessage = positionMessage |
| 408 | assignment | 값을 대상에 대입합니다: FPositionMessage = fPositionMessage |
| 408 | assignment | 값을 대상에 대입합니다: SpeedMessage = speedMessage |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(Position) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(FPosition) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(Speed) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(PositionMessage) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(FPositionMessage) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(SpeedMessage) |
| 409 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Notify(name) |
| 409 | foreach | 컬렉션 요소를 순회합니다: foreach (var name in new[] { nameof(Position), nameof(FPosition), nameof(Speed), nameof(PositionMessage), nameof(FPositionMessage), nameof(SpeedMessage) }) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["SetFeedback"]
 N0["L407 if"]
 M -->|포함| N0
 N1["L409 foreach"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Notify` · L411–411

[Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:411–411](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L411-L411)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CManualPowerStageAxis.Notify(string?) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:18211:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| name | string? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:387–387](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L387-L387) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:388–388](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L388-L388) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:389–389](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L389-L389) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:390–390](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L390-L390) | Notify | False |
| [Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs:409–409](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs#L409-L409) | Notify | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 411 | .Invoke | resolved · 동적 구현 선택 가능 | void System.ComponentModel.PropertyChangedEventHandler.Invoke(object?, System.ComponentModel.PropertyChangedEventArgs) |
| 411 | new | resolved | System.ComponentModel.PropertyChangedEventArgs.PropertyChangedEventArgs(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, new(name)) |
| 411 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(name) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CManualPowerStagePanel.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
