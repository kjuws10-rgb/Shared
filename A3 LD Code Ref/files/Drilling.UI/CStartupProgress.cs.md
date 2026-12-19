# Drilling.UI/CStartupProgress.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 6e7fa7ec411d48c82656d6edd6610efd85bc9d50dfb355e89db8043185e271e6 |
| 파일 분류 | code |
| 원본 크기/행 | 4,097 bytes / 101 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../diagrams/files/2d5f3ae9bb868db58663.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| EN_STARTUP_STAGE | EnumDeclaration | 8–8 | EN_STARTUP_STAGE |
| CStartupProgress | ClassDeclaration | 10–101 | CStartupProgress |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| Resources | EnumMemberDeclaration | L8–8 | Drilling.UI.EN_STARTUP_STAGE.Resources |
| Managers | EnumMemberDeclaration | L8–8 | Drilling.UI.EN_STARTUP_STAGE.Managers |
| Devices | EnumMemberDeclaration | L8–8 | Drilling.UI.EN_STARTUP_STAGE.Devices |
| Menus | EnumMemberDeclaration | L8–8 | Drilling.UI.EN_STARTUP_STAGE.Menus |
| Recipe | EnumMemberDeclaration | L8–8 | Drilling.UI.EN_STARTUP_STAGE.Recipe |
| Process | EnumMemberDeclaration | L8–8 | Drilling.UI.EN_STARTUP_STAGE.Process |
| Main | EnumMemberDeclaration | L8–8 | Drilling.UI.EN_STARTUP_STAGE.Main |
| Names | FieldDeclaration | L12–17 | string[] Drilling.UI.CStartupProgress.Names |
| _elapsed | FieldDeclaration | L18–18 | System.Diagnostics.Stopwatch Drilling.UI.CStartupProgress._elapsed |
| _starts | FieldDeclaration | L19–19 | long[] Drilling.UI.CStartupProgress._starts |
| _shown | FieldDeclaration | L20–20 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress._shown |
| _closed | FieldDeclaration | L21–21 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress._closed |
| _window | FieldDeclaration | L22–22 | Drilling.UI.Popup.CStartupProgressWindow? Drilling.UI.CStartupProgress._window |
| _stage | FieldDeclaration | L23–23 | Drilling.UI.EN_STARTUP_STAGE Drilling.UI.CStartupProgress._stage |
| _warnings | FieldDeclaration | L24–24 | string?[] Drilling.UI.CStartupProgress._warnings |
| MainPrepared | PropertyDeclaration | L26–26 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress.MainPrepared |
| get_MainPrepared | GetAccessorDeclaration | L26–26 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress.MainPrepared.get |
| CurrentName | PropertyDeclaration | L27–27 | string Drilling.UI.CStartupProgress.CurrentName |
| Warnings | PropertyDeclaration | L28–28 | string Drilling.UI.CStartupProgress.Warnings |
| ShowAsync | MethodDeclaration | L30–58 | System.Threading.Tasks.Task Drilling.UI.CStartupProgress.ShowAsync() |
| Begin | MethodDeclaration | L60–65 | void Drilling.UI.CStartupProgress.Begin(Drilling.UI.EN_STARTUP_STAGE, string) |
| Complete | MethodDeclaration | L67–72 | void Drilling.UI.CStartupProgress.Complete(Drilling.UI.EN_STARTUP_STAGE, string, bool) |
| LogStage | MethodDeclaration | L74–80 | void Drilling.UI.CStartupProgress.LogStage(Drilling.UI.EN_STARTUP_STAGE, string, string) |
| FinishAsync | MethodDeclaration | L82–87 | System.Threading.Tasks.Task Drilling.UI.CStartupProgress.FinishAsync() |
| RecordResult | MethodDeclaration | L89–98 | void Drilling.UI.CStartupProgress.RecordResult(System.Exception?) |
| Close | MethodDeclaration | L100–100 | void Drilling.UI.CStartupProgress.Close() |

## 멤버별 상세 계약·호출·처리 해설

### EnumMemberDeclaration `Resources` · L8–8

[Drilling.UI/CStartupProgress.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE.Resources |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:142:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Managers` · L8–8

[Drilling.UI/CStartupProgress.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE.Managers |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:142:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Devices` · L8–8

[Drilling.UI/CStartupProgress.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE.Devices |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:142:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Menus` · L8–8

[Drilling.UI/CStartupProgress.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE.Menus |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:142:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Recipe` · L8–8

[Drilling.UI/CStartupProgress.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE.Recipe |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:142:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Process` · L8–8

[Drilling.UI/CStartupProgress.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE.Process |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:142:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EnumMemberDeclaration `Main` · L8–8

[Drilling.UI/CStartupProgress.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE.Main |
| 접근/수식자 | Public /  |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:142:EnumDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `Names` · L12–17

[Drilling.UI/CStartupProgress.cs:12–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L12-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string[] Drilling.UI.CStartupProgress.Names |
| 접근/수식자 | Private / private, static, readonly |
| 반환/값 타입 | string[] |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 12 | variable-initializer | 변수의 초기값을 지정합니다: Names = [ "실행 환경 및 화면 리소스 로드", "시스템 설정 로드 및 Manager 생성", "Interface 및 Motion 초기화 시작", "메뉴 생성", "Recipe 로드", "가공 데이터 구성", "Main 화면 구성" ] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_elapsed` · L18–18

[Drilling.UI/CStartupProgress.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Diagnostics.Stopwatch Drilling.UI.CStartupProgress._elapsed |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Diagnostics.Stopwatch |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 18 | Stopwatch.StartNew | resolved | System.Diagnostics.Stopwatch System.Diagnostics.Stopwatch.StartNew() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.StartNew() |
| 18 | variable-initializer | 변수의 초기값을 지정합니다: _elapsed = Stopwatch.StartNew() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_starts` · L19–19

[Drilling.UI/CStartupProgress.cs:19–19](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L19-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | long[] Drilling.UI.CStartupProgress._starts |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | long[] |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | variable-initializer | 변수의 초기값을 지정합니다: _starts = new long[Names.Length] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_shown` · L20–20

[Drilling.UI/CStartupProgress.cs:20–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L20-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress._shown |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 20 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 20 | variable-initializer | 변수의 초기값을 지정합니다: _shown = new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_closed` · L21–21

[Drilling.UI/CStartupProgress.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress._closed |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 21 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |
| 21 | variable-initializer | 변수의 초기값을 지정합니다: _closed = new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_window` · L22–22

[Drilling.UI/CStartupProgress.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Popup.CStartupProgressWindow? Drilling.UI.CStartupProgress._window |
| 접근/수식자 | Private / private, volatile |
| 반환/값 타입 | Drilling.UI.Popup.CStartupProgressWindow? |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_stage` · L23–23

[Drilling.UI/CStartupProgress.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L23-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.EN_STARTUP_STAGE Drilling.UI.CStartupProgress._stage |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.UI.EN_STARTUP_STAGE |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_warnings` · L24–24

[Drilling.UI/CStartupProgress.cs:24–24](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L24-L24)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string?[] Drilling.UI.CStartupProgress._warnings |
| 접근/수식자 | Private / private, readonly |
| 반환/값 타입 | string?[] |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 24 | variable-initializer | 변수의 초기값을 지정합니다: _warnings = new string?[Names.Length] |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `MainPrepared` · L26–26

[Drilling.UI/CStartupProgress.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress.MainPrepared |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | new | resolved | System.Threading.Tasks.TaskCompletionSource.TaskCompletionSource(System.Threading.Tasks.TaskCreationOptions) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(TaskCreationOptions.RunContinuationsAsynchronously) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_MainPrepared` · L26–26

[Drilling.UI/CStartupProgress.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L26-L26)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.TaskCompletionSource Drilling.UI.CStartupProgress.MainPrepared.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Threading.Tasks.TaskCompletionSource |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CurrentName` · L27–27

[Drilling.UI/CStartupProgress.cs:27–27](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L27-L27)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CStartupProgress.CurrentName |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `Warnings` · L28–28

[Drilling.UI/CStartupProgress.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L28-L28)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.UI.CStartupProgress.Warnings |
| 접근/수식자 | Public / public |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 28 | string.Join | resolved | string string.Join(string?, System.Collections.Generic.IEnumerable<string?>) |
| 28 | _warnings.Where | resolved | System.Collections.Generic.IEnumerable<string?> System.Collections.Generic.IEnumerable<string?>.Where<string?>(System.Func<string?, bool>) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.Join(Environment.NewLine, _warnings.Where(message => message is not null)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _warnings.Where(message => message is not null) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `ShowAsync` · L30–58

[Drilling.UI/CStartupProgress.cs:30–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L30-L58)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.CStartupProgress.ShowAsync() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:36–36](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L36-L36) | startup.ShowAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 33 | new Thread | candidate | OverloadResolutionFailure |
| 37 | new CStartupProgressWindow | resolved | Drilling.UI.Popup.CStartupProgressWindow.CStartupProgressWindow(string[]) · Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:23 |
| 39 | _shown.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 40 | window.Dispatcher.BeginInvokeShutdown | unresolved | None |
| 41 | window.Show | unresolved | None |
| 42 | Dispatcher.Run | unresolved | None |
| 46 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, System.Exception) · Drilling.Common/Log/CLogManager.cs:1531 |
| 51 | _shown.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 52 | _closed.TrySetResult | resolved | bool System.Threading.Tasks.TaskCompletionSource.TrySetResult() |
| 55 | thread.SetApartmentState | resolved | void System.Threading.Thread.SetApartmentState(System.Threading.ApartmentState) |
| 56 | thread.Start | resolved | void System.Threading.Thread.Start() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new Thread(() => { try { var window = new CStartupProgressWindow(Names); _window = window; window.ContentRendered += (_, _) => _shown.TrySetResult(); window.Closed += (_, _) => window.Dispatcher.BeginInvokeShutdown(Dispa… |
| 33 | local-declaration | 지역 변수를 선언합니다: var thread = new Thread(() => { try { var window = new CStartupProgressWindow(Names); _window = window; window.ContentRendered += (_, _) => _shown.TrySetResult(); window.Closed += (_, _) => window.Dispatcher.BeginInvokeShutdown(Di |
| 33 | variable-initializer | 변수의 초기값을 지정합니다: thread = new Thread(() => { try { var window = new CStartupProgressWindow(Names); _window = window; window.ContentRendered += (_, _) => _shown.TrySetResult(); window.Closed += (_, _) => window.Dispatcher.BeginInvokeShutdown(Dispat |
| 35 | try | 예외 처리 범위입니다: try |
| 37 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CStartupProgressWindow(Names) |
| 37 | local-declaration | 지역 변수를 선언합니다: var window = new CStartupProgressWindow(Names); |
| 37 | variable-initializer | 변수의 초기값을 지정합니다: window = new CStartupProgressWindow(Names) |
| 38 | assignment | 값을 대상에 대입합니다: _window = window |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _shown.TrySetResult() |
| 39 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.ContentRendered += (_, _) => _shown.TrySetResult() |
| 40 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Dispatcher.BeginInvokeShutdown(DispatcherPriority.Normal) |
| 40 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: window.Closed += (_, _) => window.Dispatcher.BeginInvokeShutdown(DispatcherPriority.Normal) |
| 41 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: window.Show() |
| 42 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Run() |
| 44 | catch | 지정 예외를 처리합니다: catch (Exception error) |
| 46 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("STARTUP_WINDOW_FAILED", error) |
| 48 | finally | 종료 정리 구간입니다: finally |
| 50 | assignment | 값을 대상에 대입합니다: _window = null |
| 51 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _shown.TrySetResult() |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _closed.TrySetResult() |
| 54 | assignment | 값을 대상에 대입합니다: Name = "Startup progress" |
| 54 | assignment | 값을 대상에 대입합니다: IsBackground = true |
| 55 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: thread.SetApartmentState(ApartmentState.STA) |
| 56 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: thread.Start() |
| 57 | return | 호출자에게 값 또는 제어를 반환합니다: return _shown.Task; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["ShowAsync"]
 N0["L35 try"]
 M -->|포함| N0
 N1["L44 catch"]
 N0 -->|포함| N1
 N2["L48 finally"]
 N0 -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Begin` · L60–65

[Drilling.UI/CStartupProgress.cs:60–65](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L60-L65)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CStartupProgress.Begin(Drilling.UI.EN_STARTUP_STAGE, string) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stage | Drilling.UI.EN_STARTUP_STAGE | None | False /  |
| detail | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:37–37](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L37-L37) | startup.Begin | False |
| [Drilling.UI/CAppStartup.cs:23–23](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L23-L23) | .Begin | False |
| [Drilling.UI/CAppStartup.cs:62–62](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L62-L62) | .Begin | False |
| [Drilling.UI/CAppStartup.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L93-L93) | .Begin | False |
| [Drilling.UI/CRootView.cs:1717–1717](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1717-L1717) | .Begin | False |
| [Drilling.UI/CRootView.cs:1745–1745](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1745-L1745) | .Begin | False |
| [Drilling.UI/CRootView.cs:1768–1768](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1768-L1768) | .Begin | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 63 | Stopwatch.GetTimestamp | resolved | long System.Diagnostics.Stopwatch.GetTimestamp() |
| 64 | .UpdateStage | resolved | void Drilling.UI.Popup.CStartupProgressWindow.UpdateStage(int, string, bool, bool) · Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:35 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 62 | assignment | 값을 대상에 대입합니다: _stage = stage |
| 63 | assignment | 값을 대상에 대입합니다: _starts[(int)stage] = Stopwatch.GetTimestamp() |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetTimestamp() |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .UpdateStage((int)stage, detail, false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Complete` · L67–72

[Drilling.UI/CStartupProgress.cs:67–72](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L67-L72)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CStartupProgress.Complete(Drilling.UI.EN_STARTUP_STAGE, string, bool) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stage | Drilling.UI.EN_STARTUP_STAGE | None | False /  |
| detail | string | None | True / "" |
| warning | bool | None | True / false |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:44–44](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L44-L44) | startup.Complete | False |
| [Drilling.UI/CApp.xaml.cs:59–59](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L59-L59) | startup.Complete | False |
| [Drilling.UI/CAppStartup.cs:61–61](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L61-L61) | .Complete | False |
| [Drilling.UI/CAppStartup.cs:92–92](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CAppStartup.cs#L92-L92) | .Complete | False |
| [Drilling.UI/CRootView.cs:276–276](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L276-L276) | .Complete | False |
| [Drilling.UI/CRootView.cs:1730–1730](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1730-L1730) | startup.Complete | False |
| [Drilling.UI/CRootView.cs:1767–1767](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CRootView.cs#L1767-L1767) | .Complete | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 70 | LogStage | resolved | void Drilling.UI.CStartupProgress.LogStage(Drilling.UI.EN_STARTUP_STAGE, string, string) · Drilling.UI/CStartupProgress.cs:74 |
| 71 | .UpdateStage | resolved | void Drilling.UI.Popup.CStartupProgressWindow.UpdateStage(int, string, bool, bool) · Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:35 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 69 | assignment | 값을 대상에 대입합니다: _warnings[(int)stage] = $"• {Names[(int)stage]} — {detail}" |
| 69 | if | 조건에 따라 분기합니다: if (warning) |
| 70 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LogStage(stage, warning ? "WARNING" : "OK", detail) |
| 70 | conditional-expression | 조건에 따라 결과식을 선택합니다: warning ? "WARNING" : "OK" |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .UpdateStage((int)stage, detail, true, warning) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Complete"]
 N0["L69 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `LogStage` · L74–80

[Drilling.UI/CStartupProgress.cs:74–80](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L74-L80)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CStartupProgress.LogStage(Drilling.UI.EN_STARTUP_STAGE, string, string) |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| stage | Drilling.UI.EN_STARTUP_STAGE | None | False /  |
| result | string | None | False /  |
| detail | string | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CStartupProgress.cs:70–70](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L70-L70) | LogStage | False |
| [Drilling.UI/CStartupProgress.cs:93–93](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L93-L93) | LogStage | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 77 | Stopwatch.GetElapsedTime | resolved | System.TimeSpan System.Diagnostics.Stopwatch.GetElapsedTime(long) |
| 78 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |
| 79 | $"Stage={stage} Result={result} DurationMs={(long)duration.TotalMilliseconds} ElapsedMs={_elapsed.ElapsedMilliseconds} {detail}".TrimEnd | resolved | string string.TrimEnd() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 76 | local-declaration | 지역 변수를 선언합니다: long start = _starts[(int)stage]; |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: start = _starts[(int)stage] |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Stopwatch.GetElapsedTime(start) |
| 77 | conditional-expression | 조건에 따라 결과식을 선택합니다: start == 0 ? _elapsed.Elapsed : Stopwatch.GetElapsedTime(start) |
| 77 | local-declaration | 지역 변수를 선언합니다: var duration = start == 0 ? _elapsed.Elapsed : Stopwatch.GetElapsedTime(start); |
| 77 | variable-initializer | 변수의 초기값을 지정합니다: duration = start == 0 ? _elapsed.Elapsed : Stopwatch.GetElapsedTime(start) |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("STARTUP_STAGE", $"Stage={stage} Result={result} DurationMs={(long)duration.TotalMilliseconds} ElapsedMs={_elapsed.ElapsedMilliseconds} {detail}".TrimEnd()) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: $"Stage={stage} Result={result} DurationMs={(long)duration.TotalMilliseconds} ElapsedMs={_elapsed.ElapsedMilliseconds} {detail}".TrimEnd() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `FinishAsync` · L82–87

[Drilling.UI/CStartupProgress.cs:82–87](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L82-L87)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task Drilling.UI.CStartupProgress.FinishAsync() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Threading.Tasks.Task |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:63–63](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L63-L63) | startup.FinishAsync | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 84 | RecordResult | resolved | void Drilling.UI.CStartupProgress.RecordResult(System.Exception?) · Drilling.UI/CStartupProgress.cs:89 |
| 85 | Close | resolved | void Drilling.UI.CStartupProgress.Close() · Drilling.UI/CStartupProgress.cs:100 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RecordResult() |
| 85 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Close() |
| 86 | return | 호출자에게 값 또는 제어를 반환합니다: return _closed.Task; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RecordResult` · L89–98

[Drilling.UI/CStartupProgress.cs:89–98](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L89-L98)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CStartupProgress.RecordResult(System.Exception?) |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| error | System.Exception? | None | True / null |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:78–78](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L78-L78) | .RecordResult | False |
| [Drilling.UI/CStartupProgress.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L84-L84) | RecordResult | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 93 | LogStage | resolved | void Drilling.UI.CStartupProgress.LogStage(Drilling.UI.EN_STARTUP_STAGE, string, string) · Drilling.UI/CStartupProgress.cs:74 |
| 94 | .UpdateStage | resolved | void Drilling.UI.Popup.CStartupProgressWindow.UpdateStage(int, string, bool, bool) · Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:35 |
| 97 | CProgramOpenLog.Write | resolved | void Drilling.Common.Log.CProgramOpenLog.Write(string, string) · Drilling.Common/Log/CLogManager.cs:1536 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 91 | if | 조건에 따라 분기합니다: if (error is not null) |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: LogStage(_stage, "FAILED", error.Message) |
| 94 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .UpdateStage((int)_stage, $"{CurrentName} 실패", false, true) |
| 96 | conditional-expression | 조건에 따라 결과식을 선택합니다: error is not null ? "FAILED" : Warnings.Length > 0 ? "WARNING" : "OK" |
| 96 | conditional-expression | 조건에 따라 결과식을 선택합니다: Warnings.Length > 0 ? "WARNING" : "OK" |
| 96 | local-declaration | 지역 변수를 선언합니다: string result = error is not null ? "FAILED" : Warnings.Length > 0 ? "WARNING" : "OK"; |
| 96 | variable-initializer | 변수의 초기값을 지정합니다: result = error is not null ? "FAILED" : Warnings.Length > 0 ? "WARNING" : "OK" |
| 97 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CProgramOpenLog.Write("STARTUP_TOTAL", $"Result={result} TotalMs={_elapsed.ElapsedMilliseconds}") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RecordResult"]
 N0["L91 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Close` · L100–100

[Drilling.UI/CStartupProgress.cs:100–100](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L100-L100)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.CStartupProgress.Close() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/CStartupProgress.cs:239:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/CApp.xaml.cs:89–89](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L89-L89) | startup.Close | False |
| [Drilling.UI/CApp.xaml.cs:99–99](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CApp.xaml.cs#L99-L99) | .Close | False |
| [Drilling.UI/CStartupProgress.cs:85–85](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/CStartupProgress.cs#L85-L85) | Close | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 100 | .Finish | resolved | void Drilling.UI.Popup.CStartupProgressWindow.Finish() · Drilling.UI/Popup/CStartupProgressWindow.xaml.cs:56 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 100 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Finish() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../annotated/Drilling.UI/CStartupProgress.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
