# Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | eca5d22d7496210c5ad853cc010059a070eefce716da33227c5c4d8c43293047 |
| 파일 분류 | code |
| 원본 크기/행 | 1,485 bytes / 24 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/05a9ccd31038381434bc.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuCorrection | ClassDeclaration | 5–24 | CMenuCorrection |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ManualInspection | PropertyDeclaration | L8–8 | Drilling.UI.Menu.Menus.CManualInspectionController Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspection |
| get_ManualInspection | GetAccessorDeclaration | L8–8 | Drilling.UI.Menu.Menus.CManualInspectionController Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspection.get |
| ManualInspectionBlockReason | PropertyDeclaration | L9–9 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspectionBlockReason |
| get_ManualInspectionBlockReason | GetAccessorDeclaration | L9–9 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspectionBlockReason.get |
| set_ManualInspectionBlockReason | SetAccessorDeclaration | L9–9 | void Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspectionBlockReason.set |
| GuardManualInspection | MethodDeclaration | L11–23 | void Drilling.UI.Menu.Menus.CMenuCorrection.GuardManualInspection() |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `ManualInspection` · L8–8

[Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspection |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:70:ClassDeclaration |

원본 XML 주석:

````xml
/// <summary>Only the new tab uses this controller; the existing SIMPLE/INSPECTION panels remain independent.</summary>
````

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ManualInspection` · L8–8

[Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L8-L8)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Menu.Menus.CManualInspectionController Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspection.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Menu.Menus.CManualInspectionController |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:70:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `ManualInspectionBlockReason` · L9–9

[Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspectionBlockReason |
| 접근/수식자 | Public / public |
| 반환/값 타입 | System.Func<string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:70:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ManualInspectionBlockReason` · L9–9

[Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspectionBlockReason.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Func<string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:70:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_ManualInspectionBlockReason` · L9–9

[Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:9–9](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L9-L9)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuCorrection.ManualInspectionBlockReason.set |
| 접근/수식자 | Public / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:70:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<string?> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `GuardManualInspection` · L11–23

[Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:11–23](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs#L11-L23)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuCorrection.GuardManualInspection() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs:70:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 13 | ManualInspectionBlockReason | resolved · 동적 구현 선택 가능 | string? System.Func<string?>.Invoke() |
| 14 | string.IsNullOrEmpty | resolved | bool string.IsNullOrEmpty(string?) |
| 14 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 15 | CheckOperationAlarm | resolved | bool Drilling.UI.Menu.Menus.CMenuBase.CheckOperationAlarm(string) · Drilling.UI/Menu/Menus/CMenuBase.cs:15 |
| 15 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 20 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 21 | .PowerMeasure.GetSnapshot | resolved | Drilling.Common.Interface.ST_POWER_MEASURE_SNAPSHOT Drilling.Common.Interface.CPowerMeasureService.GetSnapshot() · Drilling.Common/Interface/CPowerMeasureService.cs:12 |
| 22 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 13 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ManualInspectionBlockReason() |
| 13 | local-declaration | 지역 변수를 선언합니다: var reason = ManualInspectionBlockReason(); |
| 13 | variable-initializer | 변수의 초기값을 지정합니다: reason = ManualInspectionBlockReason() |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrEmpty(reason) |
| 14 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(reason) |
| 14 | if | 조건에 따라 분기합니다: if (!string.IsNullOrEmpty(reason)) |
| 14 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(reason); |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckOperationAlarm("MANUAL INSPECTION") |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 알람으로 Manual Inspection을 실행할 수 없습니다.") |
| 15 | if | 조건에 따라 분기합니다: if (!CheckOperationAlarm("MANUAL INSPECTION")) |
| 15 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 알람으로 Manual Inspection을 실행할 수 없습니다."); |
| 16 | if | 조건에 따라 분기합니다: if (Review?.BlocksMenuNavigation == true &#124;&#124; _isReviewOperationRunning &#124;&#124; DefaultOffset.IsBusy &#124;&#124; _roughCancellation is { IsCancellationRequested: false } &#124;&#124; _fineCancellation is { IsCancellationRequested: false } &#124;&#124; _default…) |
| 20 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 Correction/Review 동작을 완료하거나 정지 확인 후 실행하세요.") |
| 20 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 Correction/Review 동작을 완료하거나 정지 확인 후 실행하세요."); |
| 21 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .PowerMeasure.GetSnapshot() |
| 21 | if | 조건에 따라 분기합니다: if (_defaultManager?.PowerMeasure.GetSnapshot().IsRunning == true) |
| 22 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Power Measure 진행 중에는 Manual Inspection을 시작할 수 없습니다.") |
| 22 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Power Measure 진행 중에는 Manual Inspection을 시작할 수 없습니다."); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["GuardManualInspection"]
 N0["L14 if"]
 M -->|포함| N0
 N1["L15 if"]
 M -->|포함| N1
 N2["L16 if"]
 M -->|포함| N2
 N3["L21 if"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuCorrection.ManualInspection.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
