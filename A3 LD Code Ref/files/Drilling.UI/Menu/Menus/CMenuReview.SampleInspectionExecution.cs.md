# Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | f5126ea4caf51660a4c20e40aceaacddb32e705d |
| 원본 SHA256 | 2bb7a14a672297d012626082543191c4fbb518e3e2f3a161043a98e789ac704b |
| 파일 분류 | code |
| 원본 크기/행 | 12,942 bytes / 268 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs) |

## 파일의 역할과 읽는 순서

WPF 화면·사용자 명령·표시 상태를 구성합니다. XAML 이벤트와 코드 비하인드, RootView의 조립 경로를 함께 추적합니다.

![파일 관계도](../../../../diagrams/files/818c4ebd76dcda754a20.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CMenuReview | ClassDeclaration | 10–268 | CMenuReview |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| _sampleReviewCancellation | FieldDeclaration | L12–12 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CMenuReview._sampleReviewCancellation |
| _sampleReviewSubmitted | FieldDeclaration | L13–13 | bool Drilling.UI.Menu.Menus.CMenuReview._sampleReviewSubmitted |
| _sampleReviewFinishing | FieldDeclaration | L14–14 | bool Drilling.UI.Menu.Menus.CMenuReview._sampleReviewFinishing |
| _sampleReviewPreviousPlan | FieldDeclaration | L15–15 | Drilling.Common.Review.ST_REVIEW_PLAN? Drilling.UI.Menu.Menus.CMenuReview._sampleReviewPreviousPlan |
| SampleReviewBlockReason | PropertyDeclaration | L17–17 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuReview.SampleReviewBlockReason |
| get_SampleReviewBlockReason | GetAccessorDeclaration | L17–17 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuReview.SampleReviewBlockReason.get |
| set_SampleReviewBlockReason | SetAccessorDeclaration | L17–17 | void Drilling.UI.Menu.Menus.CMenuReview.SampleReviewBlockReason.set |
| IsSampleReviewActive | PropertyDeclaration | L18–18 | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewActive |
| CanStopSampleReview | PropertyDeclaration | L19–20 | bool Drilling.UI.Menu.Menus.CMenuReview.CanStopSampleReview |
| SampleReviewResults | PropertyDeclaration | L21–21 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResults |
| get_SampleReviewResults | GetAccessorDeclaration | L21–21 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResults.get |
| set_SampleReviewResults | SetAccessorDeclaration | L21–21 | void Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResults.set |
| SampleReviewResultsChanged | EventFieldDeclaration | L22–22 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResultsChanged |
| StartSampleReviewAsync | MethodDeclaration | L24–122 | System.Threading.Tasks.Task<string?> Drilling.UI.Menu.Menus.CMenuReview.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) |
| StopSampleReview | MethodDeclaration | L124–145 | void Drilling.UI.Menu.Menus.CMenuReview.StopSampleReview() |
| CanStartSampleReview | MethodDeclaration | L147–154 | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() |
| NotifySampleReviewStateChanged | MethodDeclaration | L156–161 | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() |
| RunSampleReview | MethodDeclaration | L163–229 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_SEQUENCE_STATUS> Drilling.UI.Menu.Menus.CMenuReview.RunSampleReview(Drilling.Common.Review.ST_REVIEW_PLAN, string, Drilling.Common.Managers.ST_RECIPE_DEFINITION, string, Drilling.UI.Views.CSampleInspectionPreviewRequest, System.Threading.CancellationToken) |
| PointId | LocalFunctionStatement | L169–170 | Drilling.UI.Views.CSampleReviewPointId PointId(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| Publish | LocalFunctionStatement | L173–196 | void Publish(Drilling.Common.Review.ST_REVIEW_PLAN) |
| FlushMeasurements | LocalFunctionStatement | L197–208 | void FlushMeasurements() |
| CreateSampleReviewRunPlan | MethodDeclaration | L231–267 | Drilling.Common.Review.ST_REVIEW_PLAN Drilling.UI.Menu.Menus.CMenuReview.CreateSampleReviewRunPlan(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget>) |

## 멤버별 상세 계약·호출·처리 해설

### FieldDeclaration `_sampleReviewCancellation` · L12–12

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:12–12](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L12-L12)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.CancellationTokenSource? Drilling.UI.Menu.Menus.CMenuReview._sampleReviewCancellation |
| 접근/수식자 | Private / private |
| 반환/값 타입 | System.Threading.CancellationTokenSource? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleReviewSubmitted` · L13–13

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:13–13](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L13-L13)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview._sampleReviewSubmitted |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleReviewFinishing` · L14–14

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:14–14](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L14-L14)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview._sampleReviewFinishing |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### FieldDeclaration `_sampleReviewPreviousPlan` · L15–15

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:15–15](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L15-L15)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_PLAN? Drilling.UI.Menu.Menus.CMenuReview._sampleReviewPreviousPlan |
| 접근/수식자 | Private / private |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_PLAN? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleReviewBlockReason` · L17–17

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuReview.SampleReviewBlockReason |
| 접근/수식자 | Internal / internal |
| 반환/값 타입 | System.Func<string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleReviewBlockReason` · L17–17

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Func<string?> Drilling.UI.Menu.Menus.CMenuReview.SampleReviewBlockReason.get |
| 접근/수식자 | Internal / get |
| 반환/값 타입 | System.Func<string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SampleReviewBlockReason` · L17–17

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:17–17](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L17-L17)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.SampleReviewBlockReason.set |
| 접근/수식자 | Internal / set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | System.Func<string?> | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `IsSampleReviewActive` · L18–18

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:18–18](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L18-L18)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview.IsSampleReviewActive |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `CanStopSampleReview` · L19–20

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:19–20](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L19-L20)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview.CanStopSampleReview |
| 접근/수식자 | Public / public |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### PropertyDeclaration `SampleReviewResults` · L21–21

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResults |
| 접근/수식자 | Public / public |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_SampleReviewResults` · L21–21

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewResultFrame? Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResults.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewResultFrame? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### SetAccessorDeclaration `set_SampleReviewResults` · L21–21

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:21–21](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L21-L21)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResults.set |
| 접근/수식자 | Private / private, set |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | Drilling.UI.Views.CSampleReviewResultFrame? | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### EventFieldDeclaration `SampleReviewResultsChanged` · L22–22

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:22–22](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L22-L22)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.EventHandler? Drilling.UI.Menu.Menus.CMenuReview.SampleReviewResultsChanged |
| 접근/수식자 | Public / public, event |
| 반환/값 타입 | System.EventHandler? |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StartSampleReviewAsync` · L24–122

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:24–122](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L24-L122)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<string?> Drilling.UI.Menu.Menus.CMenuReview.StartSampleReviewAsync(Drilling.UI.Views.CSampleInspectionPreviewRequest, string, string) |
| 접근/수식자 | Public / public, async |
| 반환/값 타입 | System.Threading.Tasks.Task<string?> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| recipeId | string | None | False /  |
| runId | string | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 26 | CanStartSampleReview | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:147 |
| 27 | recipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 27 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 28 | recipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 29 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 31 | BuildSampleInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:84 |
| 33 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 39 | CReviewShiftOffsetDialog.Show | resolved | Drilling.UI.Popup.EN_REVIEW_SHIFT_OFFSET_CHOICE Drilling.UI.Popup.CReviewShiftOffsetDialog.Show(Drilling.Common.Station.ST_MANUAL_MOF_COMPLETION, string, string?) · Drilling.UI/Popup/CReviewShiftOffsetDialog.xaml.cs:47 |
| 44 | CRecipeConfirmDialog.ShowConfirmation | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 52 | CanStartSampleReview | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:147 |
| 53 | new CancellationTokenSource | resolved | System.Threading.CancellationTokenSource.CancellationTokenSource() |
| 58 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 59 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 60 | Dispatcher.Yield | unresolved | None |
| 61 | _recipeManager.LoadRecipes | resolved | System.Threading.Tasks.Task<System.Collections.Generic.IReadOnlyList<Drilling.Common.Managers.ST_RECIPE_DEFINITION>> Drilling.Common.Managers.CRecipeManager.LoadRecipes(System.Threading.CancellationToken) · Drilling.Common/Managers/CRecipeManager.cs:40 |
| 62 | recipes.FirstOrDefault | resolved | Drilling.Common.Managers.ST_RECIPE_DEFINITION? System.Collections.Generic.IEnumerable<Drilling.Common.Managers.ST_RECIPE_DEFINITION>.FirstOrDefault<Drilling.Common.Managers.ST_RECIPE_DEFINITION>(System.Func<Drilling.Common.Managers.ST_RECIPE_DEFINITION, bool>) |
| 62 | item.Id.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 63 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 64 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_PLAN> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_PLAN>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN>, System.Threading.CancellationToken) |
| 66 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 67 | _reviewManager.CreateAllPlan | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 68 | CreateSampleReviewRunPlan | resolved | Drilling.Common.Review.ST_REVIEW_PLAN Drilling.UI.Menu.Menus.CMenuReview.CreateSampleReviewRunPlan(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget>) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:231 |
| 71 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 72 | recipeId.Equals | resolved | bool string.Equals(string?, System.StringComparison) |
| 72 | _selectedRecipeIdProvider | resolved · 동적 구현 선택 가능 | string System.Func<string>.Invoke() |
| 73 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 74 | CheckOperationAlarm | resolved | bool Drilling.UI.Menu.Menus.CMenuBase.CheckOperationAlarm(string) · Drilling.UI/Menu/Menus/CMenuBase.cs:15 |
| 76 | ResolveReviewProduct | resolved | System.Threading.Tasks.Task<(string? ProductId, string Message)> Drilling.UI.Menu.Menus.CMenuReview.ResolveReviewProduct(Drilling.Common.Review.ST_REVIEW_PLAN, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.cs:4367 |
| 77 | token.ThrowIfCancellationRequested | resolved | void System.Threading.CancellationToken.ThrowIfCancellationRequested() |
| 78 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 79 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 81 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 82 | RunSampleReview | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_SEQUENCE_STATUS> Drilling.UI.Menu.Menus.CMenuReview.RunSampleReview(Drilling.Common.Review.ST_REVIEW_PLAN, string, Drilling.Common.Managers.ST_RECIPE_DEFINITION, string, Drilling.UI.Views.CSampleInspectionPreviewRequest, System.Threading.CancellationToken) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:163 |
| 84 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 87 | ReportAndShowReviewFailure | resolved | void Drilling.UI.Menu.Menus.CMenuReview.ReportAndShowReviewFailure(string) · Drilling.UI/Menu/Menus/CMenuReview.cs:4515 |
| 93 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 93 | string.IsNullOrWhiteSpace | resolved | bool string.IsNullOrWhiteSpace(string?) |
| 96 | refresh | resolved · 동적 구현 선택 가능 | System.Threading.Tasks.Task System.Func<System.Threading.Tasks.Task>.Invoke() |
| 99 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 106 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 111 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |
| 119 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 26 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartSampleReview() |
| 26 | if | 조건에 따라 분기합니다: if (!CanStartSampleReview()) |
| 26 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 27 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 27 | if | 조건에 따라 분기합니다: if (!recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) &#124;&#124; !recipeId.Equals(_lastRecipe?.Id, StringComparison.OrdinalIgnoreCase)) |
| 28 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Equals(_lastRecipe?.Id, StringComparison.OrdinalIgnoreCase) |
| 29 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe의 도면을 불러온 후 다시 시도해 주세요.") |
| 29 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe의 도면을 불러온 후 다시 시도해 주세요."); |
| 31 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleInspectionPreview(request) |
| 31 | local-declaration | 지역 변수를 선언합니다: var preview = BuildSampleInspectionPreview(request); |
| 31 | variable-initializer | 변수의 초기값을 지정합니다: preview = BuildSampleInspectionPreview(request) |
| 32 | if | 조건에 따라 분기합니다: if (preview.Targets.Count == 0) |
| 33 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(preview.ValidationMessage ?? "검사 대상 Shot이 없습니다. 검사 조건 또는 Shot 선택을 확인해 주세요.") |
| 33 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(preview.ValidationMessage ?? "검사 대상 Shot이 없습니다. 검사 조건 또는 Shot 선택을 확인해 주세요."); |
| 35 | local-declaration | 지역 변수를 선언합니다: var detail = $"Recipe: {recipeId}\n{preview.Summary}\n{request.InspectionMethod} / Beam {request.BeamNo}"; |
| 35 | variable-initializer | 변수의 초기값을 지정합니다: detail = $"Recipe: {recipeId}\n{preview.Summary}\n{request.InspectionMethod} / Beam {request.BeamNo}" |
| 36 | local-declaration | 지역 변수를 선언합니다: var shift = (X: 0.0, Y: 0.0); |
| 36 | variable-initializer | 변수의 초기값을 지정합니다: shift = (X: 0.0, Y: 0.0) |
| 37 | if | 조건에 따라 분기합니다: if (_stationManager.LastCompletedManualMof is { } completion) |
| 39 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CReviewShiftOffsetDialog.Show(completion, detail, recipeId) |
| 39 | local-declaration | 지역 변수를 선언합니다: var choice = CReviewShiftOffsetDialog.Show(completion, detail, recipeId); |
| 39 | variable-initializer | 변수의 초기값을 지정합니다: choice = CReviewShiftOffsetDialog.Show(completion, detail, recipeId) |
| 40 | if | 조건에 따라 분기합니다: if (choice == EN_REVIEW_SHIFT_OFFSET_CHOICE.Cancel) |
| 40 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 41 | if | 조건에 따라 분기합니다: if (choice == EN_REVIEW_SHIFT_OFFSET_CHOICE.Apply) |
| 42 | assignment | 값을 대상에 대입합니다: shift = (completion.ShiftOffsetX, completion.ShiftOffsetY) |
| 44 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CRecipeConfirmDialog.ShowConfirmation( "SAMPLE 검사 시작", $"{detail}\n\n성공 완료한 Manual MOF 이력이 없습니다.\nShift Offset 0.000 / 0.000 mm로 검사를 시작하시겠습니까?", "시작") |
| 44 | else | 앞 조건이 거짓인 경로입니다: else |
| 44 | if | 조건에 따라 분기합니다: if (!CRecipeConfirmDialog.ShowConfirmation( "SAMPLE 검사 시작", $"{detail}\n\n성공 완료한 Manual MOF 이력이 없습니다.\nShift Offset 0.000 / 0.000 mm로 검사를 시작하시겠습니까?", "시작")) |
| 49 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 52 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CanStartSampleReview() |
| 52 | if | 조건에 따라 분기합니다: if (!CanStartSampleReview()) |
| 52 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 53 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new CancellationTokenSource() |
| 53 | using-declaration | 정리할 자원을 선언합니다: using var cancellation = new CancellationTokenSource(); |
| 53 | variable-initializer | 변수의 초기값을 지정합니다: cancellation = new CancellationTokenSource() |
| 54 | assignment | 값을 대상에 대입합니다: _sampleReviewCancellation = cancellation |
| 55 | local-declaration | 지역 변수를 선언합니다: var token = cancellation.Token; |
| 55 | variable-initializer | 변수의 초기값을 지정합니다: token = cancellation.Token |
| 56 | try | 예외 처리 범위입니다: try |
| 58 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 59 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter("SAMPLE 검사 준비 중...") |
| 60 | await | 비동기 완료를 기다립니다: await Dispatcher.Yield(DispatcherPriority.Background) |
| 60 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Dispatcher.Yield(DispatcherPriority.Background) |
| 61 | await | 비동기 완료를 기다립니다: await _recipeManager.LoadRecipes(token) |
| 61 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _recipeManager.LoadRecipes(token) |
| 61 | local-declaration | 지역 변수를 선언합니다: var recipes = await _recipeManager.LoadRecipes(token); |
| 61 | variable-initializer | 변수의 초기값을 지정합니다: recipes = await _recipeManager.LoadRecipes(token) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipes.FirstOrDefault(item => item.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) |
| 62 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: item.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase) |
| 62 | local-declaration | 지역 변수를 선언합니다: var recipe = recipes.FirstOrDefault(item => item.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다."); |
| 62 | variable-initializer | 변수의 초기값을 지정합니다: recipe = recipes.FirstOrDefault(item => item.Id.Equals(recipeId, StringComparison.OrdinalIgnoreCase)) ?? throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 63 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 63 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("현재 Recipe를 찾을 수 없습니다.") |
| 64 | await | 비동기 완료를 기다립니다: await Task.Run(() => { token.ThrowIfCancellationRequested(); var allPlan = _reviewManager.CreateAllPlan(recipe, request.BeamNo, shift.X, shift.Y); return CreateSampleReviewRunPlan(request, allPlan, preview.Targets); }, token) |
| 64 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => { token.ThrowIfCancellationRequested(); var allPlan = _reviewManager.CreateAllPlan(recipe, request.BeamNo, shift.X, shift.Y); return CreateSampleReviewRunPlan(request, allPlan, preview.Targets); }, token) |
| 64 | local-declaration | 지역 변수를 선언합니다: var plan = await Task.Run(() => { token.ThrowIfCancellationRequested(); var allPlan = _reviewManager.CreateAllPlan(recipe, request.BeamNo, shift.X, shift.Y); return CreateSampleReviewRunPlan(request, allPlan, preview.Targets); },  |
| 64 | variable-initializer | 변수의 초기값을 지정합니다: plan = await Task.Run(() => { token.ThrowIfCancellationRequested(); var allPlan = _reviewManager.CreateAllPlan(recipe, request.BeamNo, shift.X, shift.Y); return CreateSampleReviewRunPlan(request, allPlan, preview.Targets); }, toke |
| 66 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 67 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.CreateAllPlan(recipe, request.BeamNo, shift.X, shift.Y) |
| 67 | local-declaration | 지역 변수를 선언합니다: var allPlan = _reviewManager.CreateAllPlan(recipe, request.BeamNo, shift.X, shift.Y); |
| 67 | variable-initializer | 변수의 초기값을 지정합니다: allPlan = _reviewManager.CreateAllPlan(recipe, request.BeamNo, shift.X, shift.Y) |
| 68 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CreateSampleReviewRunPlan(request, allPlan, preview.Targets) |
| 68 | return | 호출자에게 값 또는 제어를 반환합니다: return CreateSampleReviewRunPlan(request, allPlan, preview.Targets); |
| 71 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase) |
| 72 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _selectedRecipeIdProvider() |
| 72 | if | 조건에 따라 분기합니다: if (!recipeId.Equals(_selectedRecipeIdProvider(), StringComparison.OrdinalIgnoreCase)) |
| 73 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Recipe가 변경되었습니다. 검사 대상을 다시 확인해 주세요.") |
| 73 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Recipe가 변경되었습니다. 검사 대상을 다시 확인해 주세요."); |
| 74 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckOperationAlarm("SAMPLE REVIEW START") |
| 74 | if | 조건에 따라 분기합니다: if (!CheckOperationAlarm("SAMPLE REVIEW START")) |
| 74 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |
| 76 | await | 비동기 완료를 기다립니다: await ResolveReviewProduct(plan, token) |
| 76 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ResolveReviewProduct(plan, token) |
| 76 | local-declaration | 지역 변수를 선언합니다: var product = await ResolveReviewProduct(plan, token); |
| 76 | variable-initializer | 변수의 초기값을 지정합니다: product = await ResolveReviewProduct(plan, token) |
| 77 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: token.ThrowIfCancellationRequested() |
| 78 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(product.ProductId) |
| 78 | if | 조건에 따라 분기합니다: if (string.IsNullOrWhiteSpace(product.ProductId)) |
| 79 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Review 가능한 Glass가 없습니다. 현재 Glass와 Recipe를 확인해 주세요.") |
| 79 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Review 가능한 Glass가 없습니다. 현재 Glass와 Recipe를 확인해 주세요."); |
| 81 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE {request.Mode} 검사 시작 · {plan.ReviewPoints.Count:N0} Shot") |
| 82 | await | 비동기 완료를 기다립니다: await RunSampleReview(plan, product.ProductId, recipe, runId, request, token) |
| 82 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: RunSampleReview(plan, product.ProductId, recipe, runId, request, token) |
| 82 | local-declaration | 지역 변수를 선언합니다: var result = await RunSampleReview(plan, product.ProductId, recipe, runId, request, token); |
| 82 | variable-initializer | 변수의 초기값을 지정합니다: result = await RunSampleReview(plan, product.ProductId, recipe, runId, request, token) |
| 83 | assignment | 값을 대상에 대입합니다: _sampleReviewFinishing = true |
| 84 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 85 | if | 조건에 따라 분기합니다: if (result.State == EN_REVIEW_SEQUENCE_STATE.Failed) |
| 87 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReportAndShowReviewFailure(result.Message) |
| 89 | else | 앞 조건이 거짓인 경로입니다: else |
| 89 | if | 조건에 따라 분기합니다: if (result.State == EN_REVIEW_SEQUENCE_STATE.Completed) |
| 91 | local-declaration | 지역 변수를 선언합니다: var message = $"SAMPLE 검사 완료 · {result.CompletedCount:N0}/{result.TotalCount:N0} Shot · NG {result.NgCount:N0}"; |
| 91 | variable-initializer | 변수의 초기값을 지정합니다: message = $"SAMPLE 검사 완료 · {result.CompletedCount:N0}/{result.TotalCount:N0} Shot · NG {result.NgCount:N0}" |
| 92 | local-declaration | 지역 변수를 선언합니다: var savedPath = _reviewManager.LastSavedResultPath; |
| 92 | variable-initializer | 변수의 초기값을 지정합니다: savedPath = _reviewManager.LastSavedResultPath |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter(string.IsNullOrWhiteSpace(savedPath) ? message : $"{message} · {savedPath}") |
| 93 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: string.IsNullOrWhiteSpace(savedPath) |
| 93 | conditional-expression | 조건에 따라 결과식을 선택합니다: string.IsNullOrWhiteSpace(savedPath) ? message : $"{message} · {savedPath}" |
| 94 | if | 조건에 따라 분기합니다: if (RefreshInspectionResultsAsync is { } refresh) |
| 96 | await | 비동기 완료를 기다립니다: await refresh() |
| 96 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: refresh() |
| 96 | try | 예외 처리 범위입니다: try |
| 97 | catch | 지정 예외를 처리합니다: catch (Exception ex) |
| 99 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"{message} · 결과는 저장됐지만 화면 갱신에 실패했습니다. {ex.Message}") |
| 102 | return | 호출자에게 값 또는 제어를 반환합니다: return savedPath; |
| 104 | else | 앞 조건이 거짓인 경로입니다: else |
| 106 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter($"SAMPLE · {result.Message} ({result.CompletedCount:N0}/{result.TotalCount:N0} Shot)") |
| 109 | catch | 지정 예외를 처리합니다: catch (OperationCanceledException) when (token.IsCancellationRequested) |
| 111 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter("SAMPLE 검사를 중지했습니다.") |
| 113 | finally | 종료 정리 구간입니다: finally |
| 115 | assignment | 값을 대상에 대입합니다: _sampleReviewSubmitted = false |
| 116 | assignment | 값을 대상에 대입합니다: _sampleReviewFinishing = false |
| 117 | assignment | 값을 대상에 대입합니다: _sampleReviewPreviousPlan = null |
| 118 | assignment | 값을 대상에 대입합니다: _sampleReviewCancellation = null |
| 119 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 121 | return | 호출자에게 값 또는 제어를 반환합니다: return null; |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StartSampleReviewAsync"]
 N0["L26 if"]
 M -->|포함| N0
 N1["L27 if"]
 M -->|포함| N1
 N2["L32 if"]
 M -->|포함| N2
 N3["L37 if"]
 M -->|포함| N3
 N4["L40 if"]
 N3 -->|포함| N4
 N5["L41 if"]
 N3 -->|포함| N5
 N6["L44 else"]
 N3 -->|포함| N6
 N7["L44 if"]
 N3 -->|포함| N7
 N8["L52 if"]
 M -->|포함| N8
 N9["L56 try"]
 M -->|포함| N9
 N10["L72 if"]
 N9 -->|포함| N10
 N11["L74 if"]
 N9 -->|포함| N11
 N12["L78 if"]
 N9 -->|포함| N12
 N13["L85 if"]
 N9 -->|포함| N13
 N14["L89 else"]
 N13 -->|포함| N14
 N15["L89 if"]
 N13 -->|포함| N15
 N16["L94 if"]
 N14 -->|포함| N16
 N17["L96 try"]
 N16 -->|포함| N17
 N18["L97 catch"]
 N17 -->|포함| N18
 N19["L104 else"]
 N14 -->|포함| N19
 N20["L109 catch"]
 N9 -->|포함| N20
 N21["L113 finally"]
 N9 -->|포함| N21
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `StopSampleReview` · L124–145

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:124–145](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L124-L145)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.StopSampleReview() |
| 접근/수식자 | Public / public |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.cs:2488–2488](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.cs#L2488-L2488) | StopSampleReview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 131 | ReferenceEquals | resolved | bool object.ReferenceEquals(object?, object?) |
| 137 | _reviewManager.Stop | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 141 | cancellation.Cancel | resolved | void System.Threading.CancellationTokenSource.Cancel() |
| 142 | NotifySampleReviewStateChanged | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156 |
| 143 | _statusReporter | resolved · 동적 구현 선택 가능 | void System.Action<string>.Invoke(string) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 126 | if | 조건에 따라 분기합니다: if (!CanStopSampleReview &#124;&#124; _sampleReviewCancellation is not { } cancellation) |
| 126 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 129 | local-declaration | 지역 변수를 선언합니다: var state = _reviewManager.SequenceState; |
| 129 | variable-initializer | 변수의 초기값을 지정합니다: state = _reviewManager.SequenceState |
| 130 | if | 조건에 따라 분기합니다: if (_sampleReviewSubmitted && state == EN_REVIEW_SEQUENCE_STATE.Completed && !ReferenceEquals(_sampleReviewPreviousPlan, _reviewManager.CurrentPlan)) |
| 131 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ReferenceEquals(_sampleReviewPreviousPlan, _reviewManager.CurrentPlan) |
| 132 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 134 | try | 예외 처리 범위입니다: try |
| 136 | if | 조건에 따라 분기합니다: if (_sampleReviewSubmitted && state is EN_REVIEW_SEQUENCE_STATE.Running or EN_REVIEW_SEQUENCE_STATE.Stopping) |
| 137 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.Stop() |
| 139 | finally | 종료 정리 구간입니다: finally |
| 141 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: cancellation.Cancel() |
| 142 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifySampleReviewStateChanged() |
| 143 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _statusReporter("SAMPLE 검사 정지 요청") |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StopSampleReview"]
 N0["L126 if"]
 M -->|포함| N0
 N1["L130 if"]
 M -->|포함| N1
 N2["L134 try"]
 M -->|포함| N2
 N3["L136 if"]
 N2 -->|포함| N3
 N4["L139 finally"]
 N2 -->|포함| N4
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CanStartSampleReview` · L147–154

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:147–154](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L147-L154)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | bool Drilling.UI.Menu.Menus.CMenuReview.CanStartSampleReview() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | bool |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:26–26](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L26-L26) | CanStartSampleReview | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L52-L52) | CanStartSampleReview | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:190–190](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L190-L190) | CanStartSampleReview | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:205–205](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L205-L205) | CanStartSampleReview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 150 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 151 | SampleReviewBlockReason | resolved · 동적 구현 선택 가능 | string? System.Func<string?>.Invoke() |
| 152 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 153 | CheckOperationAlarm | resolved | bool Drilling.UI.Menu.Menus.CMenuBase.CheckOperationAlarm(string) · Drilling.UI/Menu/Menus/CMenuBase.cs:15 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 149 | if | 조건에 따라 분기합니다: if (IsInspectionNavigationLocked) |
| 150 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("다른 검사 또는 정지 처리가 진행 중입니다.") |
| 150 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("다른 검사 또는 정지 처리가 진행 중입니다."); |
| 151 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleReviewBlockReason() |
| 151 | if | 조건에 따라 분기합니다: if (SampleReviewBlockReason() is { } reason) |
| 152 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(reason) |
| 152 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(reason); |
| 153 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CheckOperationAlarm("SAMPLE REVIEW START") |
| 153 | return | 호출자에게 값 또는 제어를 반환합니다: return CheckOperationAlarm("SAMPLE REVIEW START"); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CanStartSampleReview"]
 N0["L149 if"]
 M -->|포함| N0
 N1["L151 if"]
 M -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `NotifySampleReviewStateChanged` · L156–161

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:156–161](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L156-L161)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Drilling.UI.Menu.Menus.CMenuReview.NotifySampleReviewStateChanged() |
| 접근/수식자 | Private / private |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:58–58](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L58-L58) | NotifySampleReviewStateChanged | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:84–84](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L84-L84) | NotifySampleReviewStateChanged | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:119–119](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L119-L119) | NotifySampleReviewStateChanged | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:142–142](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L142-L142) | NotifySampleReviewStateChanged | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:218–218](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L218-L218) | NotifySampleReviewStateChanged | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:329–329](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L329-L329) | NotifySampleReviewStateChanged | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L356-L356) | NotifySampleReviewStateChanged | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 158 | OnPropertyChanged | resolved | void Drilling.UI.Menu.CBindingBase.OnPropertyChanged(string?) · Drilling.UI/Menu/CBindingBase.cs:819 |
| 158 | nameof | unresolved | None |
| 159 | OnPropertyChanged | resolved | void Drilling.UI.Menu.CBindingBase.OnPropertyChanged(string?) · Drilling.UI/Menu/CBindingBase.cs:819 |
| 159 | nameof | unresolved | None |
| 160 | NotifyReviewExecutionCommandStates | resolved | void Drilling.UI.Menu.Menus.CMenuReview.NotifyReviewExecutionCommandStates(bool) · Drilling.UI/Menu/Menus/CMenuReview.cs:4404 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnPropertyChanged(nameof(IsSampleReviewActive)) |
| 158 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(IsSampleReviewActive) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: OnPropertyChanged(nameof(CanStopSampleReview)) |
| 159 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(CanStopSampleReview) |
| 160 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: NotifyReviewExecutionCommandStates(refreshBeamInspectionDisplay: false) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `RunSampleReview` · L163–229

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:163–229](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L163-L229)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_SEQUENCE_STATUS> Drilling.UI.Menu.Menus.CMenuReview.RunSampleReview(Drilling.Common.Review.ST_REVIEW_PLAN, string, Drilling.Common.Managers.ST_RECIPE_DEFINITION, string, Drilling.UI.Views.CSampleInspectionPreviewRequest, System.Threading.CancellationToken) |
| 접근/수식자 | Private / private, async |
| 반환/값 타입 | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_SEQUENCE_STATUS> |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| plan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| productId | string | None | False /  |
| recipe | Drilling.Common.Managers.ST_RECIPE_DEFINITION | None | False /  |
| runId | string | None | False /  |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| token | System.Threading.CancellationToken | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:82–82](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L82-L82) | RunSampleReview | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 167 | SampleResultCoordinateParameters | resolved | System.Collections.Generic.Dictionary<string, string> Drilling.UI.Menu.Menus.CMenuReview.SampleResultCoordinateParameters(Drilling.Common.Managers.ST_RECIPE_DEFINITION) · Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:492 |
| 171 | plan.ReviewPoints.ToDictionary | resolved | System.Collections.Generic.Dictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToDictionary<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleReviewPointId>, System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, Drilling.UI.Views.CSampleReviewMeasurement?>) |
| 172 | new ConcurrentQueue<(CSampleReviewPointId Id, CSampleReviewMeasurement Value)> | resolved | System.Collections.Concurrent.ConcurrentQueue<(Drilling.UI.Views.CSampleReviewPointId Id, Drilling.UI.Views.CSampleReviewMeasurement Value)>.ConcurrentQueue() |
| 210 | new | resolved | Drilling.UI.Views.CSampleReviewResultFrame.CSampleReviewResultFrame(string, string, string, int, System.Collections.Generic.IReadOnlyDictionary<Drilling.UI.Views.CSampleReviewPointId, Drilling.UI.Views.CSampleReviewMeasurement?>) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:42 |
| 211 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |
| 212 | new DispatcherTimer | unresolved | None |
| 214 | TimeSpan.FromMilliseconds | resolved | System.TimeSpan System.TimeSpan.FromMilliseconds(long) |
| 216 | FlushMeasurements | resolved | void FlushMeasurements() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:197 |
| 219 | timer.Start | unresolved | None |
| 222 | Task.Run | resolved | System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_SEQUENCE_STATUS> System.Threading.Tasks.Task.Run<Drilling.Common.Review.ST_REVIEW_SEQUENCE_STATUS>(System.Func<System.Threading.Tasks.Task<Drilling.Common.Review.ST_REVIEW_SEQUENCE_STATUS>?>, System.Threading.CancellationToken) |
| 222 | _reviewManager.Start | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 226 | timer.Stop | unresolved | None |
| 227 | FlushMeasurements | resolved | void FlushMeasurements() · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:197 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 167 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: SampleResultCoordinateParameters(recipe) |
| 167 | local-declaration | 지역 변수를 선언합니다: var parameters = SampleResultCoordinateParameters(recipe); |
| 167 | variable-initializer | 변수의 초기값을 지정합니다: parameters = SampleResultCoordinateParameters(recipe) |
| 171 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: plan.ReviewPoints.ToDictionary(PointId, _ => (CSampleReviewMeasurement?)null) |
| 171 | local-declaration | 지역 변수를 선언합니다: var results = plan.ReviewPoints.ToDictionary(PointId, _ => (CSampleReviewMeasurement?)null); |
| 171 | variable-initializer | 변수의 초기값을 지정합니다: results = plan.ReviewPoints.ToDictionary(PointId, _ => (CSampleReviewMeasurement?)null) |
| 172 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ConcurrentQueue<(CSampleReviewPointId Id, CSampleReviewMeasurement Value)>() |
| 172 | local-declaration | 지역 변수를 선언합니다: var pending = new ConcurrentQueue<(CSampleReviewPointId Id, CSampleReviewMeasurement Value)>(); |
| 172 | variable-initializer | 변수의 초기값을 지정합니다: pending = new ConcurrentQueue<(CSampleReviewPointId Id, CSampleReviewMeasurement Value)>() |
| 210 | assignment | 값을 대상에 대입합니다: SampleReviewResults = new(recipe.Id, runId, request.Mode, request.BeamNo, results) |
| 210 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(recipe.Id, runId, request.Mode, request.BeamNo, results) |
| 211 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 212 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new DispatcherTimer(DispatcherPriority.Background) { Interval = TimeSpan.FromMilliseconds(300) } |
| 212 | local-declaration | 지역 변수를 선언합니다: var timer = new DispatcherTimer(DispatcherPriority.Background) { Interval = TimeSpan.FromMilliseconds(300) }; |
| 212 | variable-initializer | 변수의 초기값을 지정합니다: timer = new DispatcherTimer(DispatcherPriority.Background) { Interval = TimeSpan.FromMilliseconds(300) } |
| 214 | assignment | 값을 대상에 대입합니다: Interval = TimeSpan.FromMilliseconds(300) |
| 214 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: TimeSpan.FromMilliseconds(300) |
| 216 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushMeasurements() |
| 216 | compound-assignment-or-event-subscription | 복합 대입 또는 이벤트 구독/해지 표현입니다: timer.Tick += (_, _) => FlushMeasurements() |
| 217 | assignment | 값을 대상에 대입합니다: _sampleReviewPreviousPlan = _reviewManager.CurrentPlan |
| 218 | assignment | 값을 대상에 대입합니다: _sampleReviewSubmitted = true |
| 219 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: timer.Start() |
| 220 | try | 예외 처리 범위입니다: try |
| 222 | await | 비동기 완료를 기다립니다: await Task.Run(() => _reviewManager.Start(plan, productId, Publish, token), token) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Task.Run(() => _reviewManager.Start(plan, productId, Publish, token), token) |
| 222 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: _reviewManager.Start(plan, productId, Publish, token) |
| 222 | return | 호출자에게 값 또는 제어를 반환합니다: return await Task.Run(() => _reviewManager.Start(plan, productId, Publish, token), token); |
| 224 | finally | 종료 정리 구간입니다: finally |
| 226 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: timer.Stop() |
| 227 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: FlushMeasurements() |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["RunSampleReview"]
 N0["L220 try"]
 M -->|포함| N0
 N1["L224 finally"]
 N0 -->|포함| N1
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `PointId` · L169–170

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:169–170](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L169-L170)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.UI.Views.CSampleReviewPointId PointId(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) |
| 접근/수식자 | Private / static |
| 반환/값 타입 | Drilling.UI.Views.CSampleReviewPointId |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| point | Drilling.Common.Review.ST_REVIEW_PLAN_POINT | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:194–194](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L194-L194) | PointId | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 170 | new | resolved | Drilling.UI.Views.CSampleReviewPointId.CSampleReviewPointId(int, int, int) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:30 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 170 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.CellNo, point.ShotNo, point.HeadNo) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `Publish` · L173–196

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:173–196](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L173-L196)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void Publish(Drilling.Common.Review.ST_REVIEW_PLAN) |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| update | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 181 | HasReviewLevelResult | resolved | bool Drilling.UI.Menu.Menus.CMenuReview.HasReviewLevelResult(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.cs:5018 |
| 185 | CManualInspectionCoordinateBridge.FromVision | resolved | Drilling.Common.Review.ManualInspection.ST_MANUAL_OFFSET Drilling.Common.Review.CManualInspectionCoordinateBridge.FromVision(double, double, Drilling.Common.Review.EN_VISION_FLIP_TYPE, System.Collections.Generic.IReadOnlyDictionary<string, string>, int) · Drilling.Common/Review/CManualInspectionCoordinateBridge.cs:15 |
| 191 | System.Diagnostics.Trace.TraceWarning | resolved | void System.Diagnostics.Trace.TraceWarning(string?) |
| 194 | pending.Enqueue | resolved | void System.Collections.Concurrent.ConcurrentQueue<(Drilling.UI.Views.CSampleReviewPointId Id, Drilling.UI.Views.CSampleReviewMeasurement Value)>.Enqueue((Drilling.UI.Views.CSampleReviewPointId Id, Drilling.UI.Views.CSampleReviewMeasurement Value)) |
| 194 | PointId | resolved | Drilling.UI.Views.CSampleReviewPointId PointId(Drilling.Common.Review.ST_REVIEW_PLAN_POINT) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:169 |
| 194 | new | resolved | Drilling.UI.Views.CSampleReviewMeasurement.CSampleReviewMeasurement(string, double?, double?) · Drilling.UI/Views/CManualInspectionSamplePreviewContract.cs:31 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 176 | if | 조건에 따라 분기합니다: if (update.PointUpdates is not { } points) |
| 176 | return | 호출자에게 값 또는 제어를 반환합니다: return; |
| 177 | foreach | 컬렉션 요소를 순회합니다: foreach (var point in points) |
| 179 | continue | 다음 반복으로 진행합니다: continue; |
| 179 | if | 조건에 따라 분기합니다: if (point.State is not (EN_REVIEW_POINT_STATE.Ok or EN_REVIEW_POINT_STATE.Ng)) |
| 180 | local-declaration | 지역 변수를 선언합니다: double? x = null, y = null; |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: x = null |
| 180 | variable-initializer | 변수의 초기값을 지정합니다: y = null |
| 181 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: HasReviewLevelResult(point) |
| 181 | if | 조건에 따라 분기합니다: if (HasReviewLevelResult(point)) |
| 183 | try | 예외 처리 범위입니다: try |
| 185 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CManualInspectionCoordinateBridge.FromVision( point.ErrorX, point.ErrorY, update.VisionFlipType, parameters, point.HeadNo) |
| 185 | local-declaration | 지역 변수를 선언합니다: var offset = CManualInspectionCoordinateBridge.FromVision( point.ErrorX, point.ErrorY, update.VisionFlipType, parameters, point.HeadNo); |
| 185 | variable-initializer | 변수의 초기값을 지정합니다: offset = CManualInspectionCoordinateBridge.FromVision( point.ErrorX, point.ErrorY, update.VisionFlipType, parameters, point.HeadNo) |
| 187 | assignment | 값을 대상에 대입합니다: x = offset.XUm |
| 187 | assignment | 값을 대상에 대입합니다: y = offset.YUm |
| 187 | if | 조건에 따라 분기합니다: if (offset.IsFinite) |
| 189 | catch | 지정 예외를 처리합니다: catch (InvalidOperationException error) |
| 191 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: System.Diagnostics.Trace.TraceWarning("SAMPLE Review display conversion: " + error.Message) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pending.Enqueue((PointId(point), new(point.Judge, x, y))) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: PointId(point) |
| 194 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(point.Judge, x, y) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Publish"]
 N0["L176 if"]
 M -->|포함| N0
 N1["L177 foreach"]
 M -->|포함| N1
 N2["L179 if"]
 N1 -->|포함| N2
 N3["L181 if"]
 N1 -->|포함| N3
 N4["L183 try"]
 N3 -->|포함| N4
 N5["L187 if"]
 N4 -->|포함| N5
 N6["L189 catch"]
 N4 -->|포함| N6
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### LocalFunctionStatement `FlushMeasurements` · L197–208

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:197–208](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L197-L208)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | void FlushMeasurements() |
| 접근/수식자 | Private /  |
| 반환/값 타입 | void |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:216–216](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L216-L216) | FlushMeasurements | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:227–227](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L227-L227) | FlushMeasurements | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 201 | pending.TryDequeue | resolved | bool System.Collections.Concurrent.ConcurrentQueue<(Drilling.UI.Views.CSampleReviewPointId Id, Drilling.UI.Views.CSampleReviewMeasurement Value)>.TryDequeue(out (Drilling.UI.Views.CSampleReviewPointId Id, Drilling.UI.Views.CSampleReviewMeasurement Value)) |
| 203 | Equals | resolved | bool object.Equals(object?, object?) |
| 207 | .Invoke | resolved · 동적 구현 선택 가능 | void System.EventHandler.Invoke(object?, System.EventArgs) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 199 | local-declaration | 지역 변수를 선언합니다: var dirty = false; |
| 199 | variable-initializer | 변수의 초기값을 지정합니다: dirty = false |
| 200 | local-declaration | 지역 변수를 선언합니다: var count = pending.Count; |
| 200 | variable-initializer | 변수의 초기값을 지정합니다: count = pending.Count |
| 201 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: pending.TryDequeue(out var measurement) |
| 201 | variable-initializer | 변수의 초기값을 지정합니다: index = 0 |
| 201 | for | 초기화·조건·증감이 있는 반복입니다: for (var index = 0; index < count && pending.TryDequeue(out var measurement); index++) |
| 203 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Equals(results[measurement.Id], measurement.Value) |
| 203 | continue | 다음 반복으로 진행합니다: continue; |
| 203 | if | 조건에 따라 분기합니다: if (Equals(results[measurement.Id], measurement.Value)) |
| 204 | assignment | 값을 대상에 대입합니다: results[measurement.Id] = measurement.Value |
| 205 | assignment | 값을 대상에 대입합니다: dirty = true |
| 207 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Invoke(this, EventArgs.Empty) |
| 207 | if | 조건에 따라 분기합니다: if (dirty) |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["FlushMeasurements"]
 N0["L201 for"]
 M -->|포함| N0
 N1["L203 if"]
 N0 -->|포함| N1
 N2["L207 if"]
 M -->|포함| N2
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `CreateSampleReviewRunPlan` · L231–267

[Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:231–267](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L231-L267)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_PLAN Drilling.UI.Menu.Menus.CMenuReview.CreateSampleReviewRunPlan(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN, System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget>) |
| 접근/수식자 | Internal / internal, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_PLAN |
| 소속 타입 | source:Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:226:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| request | Drilling.UI.Views.CSampleInspectionPreviewRequest | None | False /  |
| allPlan | Drilling.Common.Review.ST_REVIEW_PLAN | None | False /  |
| confirmedTargets | System.Collections.Generic.IReadOnlyList<Drilling.UI.Views.CSampleInspectionTarget> | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs:68–68](https://github.com/kjuws10-rgb/A3Drilling/blob/f5126ea4caf51660a4c20e40aceaacddb32e705d/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs#L68-L68) | CreateSampleReviewRunPlan | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 236 | confirmedTargets.ToHashSet | resolved | System.Collections.Generic.HashSet<Drilling.UI.Views.CSampleInspectionTarget> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.ToHashSet<Drilling.UI.Views.CSampleInspectionTarget>() |
| 237 | BuildSampleInspectionPreview | resolved | Drilling.UI.Views.CSampleInspectionPreview Drilling.UI.Menu.Menus.CMenuReview.BuildSampleInspectionPreview(Drilling.UI.Views.CSampleInspectionPreviewRequest, Drilling.Common.Review.ST_REVIEW_PLAN) · Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionPreview.cs:100 |
| 240 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 241 | confirmed.SetEquals | resolved | bool System.Collections.Generic.HashSet<Drilling.UI.Views.CSampleInspectionTarget>.SetEquals(System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>) |
| 242 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 244 | targets.Select(target => target.ShotKey).ToHashSet | resolved | System.Collections.Generic.HashSet<string> System.Collections.Generic.IEnumerable<string>.ToHashSet<string>(System.Collections.Generic.IEqualityComparer<string>?) |
| 244 | targets.Select | resolved | System.Collections.Generic.IEnumerable<string> System.Collections.Generic.IEnumerable<Drilling.UI.Views.CSampleInspectionTarget>.Select<Drilling.UI.Views.CSampleInspectionTarget, string>(System.Func<Drilling.UI.Views.CSampleInspectionTarget, string>) |
| 245 | allPlan.ReviewPoints.Where(point => keys.Contains(point.ShotKey)).ToArray | resolved | Drilling.Common.Review.ST_REVIEW_PLAN_POINT[] System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.ToArray<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>() |
| 245 | allPlan.ReviewPoints.Where | resolved | System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT> System.Collections.Generic.IEnumerable<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>.Where<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>(System.Func<Drilling.Common.Review.ST_REVIEW_PLAN_POINT, bool>) |
| 245 | keys.Contains | resolved | bool System.Collections.Generic.HashSet<string>.Contains(string) |
| 248 | new ST_REVIEW_CORRECTION_PLAN | resolved | Drilling.Common.Review.ST_REVIEW_CORRECTION_PLAN.ST_REVIEW_CORRECTION_PLAN(Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, int) · Drilling.Common/Review/CReviewManager.cs:4262 |
| 251 | new ST_REVIEW_CORRECTION_PLAN | resolved | Drilling.Common.Review.ST_REVIEW_CORRECTION_PLAN.ST_REVIEW_CORRECTION_PLAN(Drilling.Common.Review.EN_REVIEW_CORRECTION_RULE, Drilling.Common.Review.EN_REVIEW_CORRECTION_SCOPE, System.Collections.Generic.IReadOnlyList<Drilling.Common.Review.ST_REVIEW_PLAN_POINT>, Drilling.Common.Review.EN_REVIEW_REFERENCE_LINE, int) · Drilling.Common/Review/CReviewManager.cs:4262 |
| 263 | new ArgumentException | resolved | System.ArgumentException.ArgumentException(string?, string?) |
| 263 | nameof | unresolved | None |
| 265 | request.Mode.Replace | resolved | string string.Replace(char, char) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 236 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmedTargets.ToHashSet() |
| 236 | local-declaration | 지역 변수를 선언합니다: var confirmed = confirmedTargets.ToHashSet(); |
| 236 | variable-initializer | 변수의 초기값을 지정합니다: confirmed = confirmedTargets.ToHashSet() |
| 237 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: BuildSampleInspectionPreview(request, allPlan) |
| 237 | local-declaration | 지역 변수를 선언합니다: var preview = BuildSampleInspectionPreview(request, allPlan); |
| 237 | variable-initializer | 변수의 초기값을 지정합니다: preview = BuildSampleInspectionPreview(request, allPlan) |
| 238 | local-declaration | 지역 변수를 선언합니다: var targets = preview.Targets; |
| 238 | variable-initializer | 변수의 초기값을 지정합니다: targets = preview.Targets |
| 239 | if | 조건에 따라 분기합니다: if (preview.ValidationMessage is { } validationMessage) |
| 240 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException(validationMessage) |
| 240 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException(validationMessage); |
| 241 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: confirmed.SetEquals(targets) |
| 241 | if | 조건에 따라 분기합니다: if (confirmed.Count == 0 &#124;&#124; !confirmed.SetEquals(targets)) |
| 242 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("Recipe 또는 Setting 변경으로 검사 대상이 달라졌습니다. 도면을 다시 확인해 주세요.") |
| 242 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("Recipe 또는 Setting 변경으로 검사 대상이 달라졌습니다. 도면을 다시 확인해 주세요."); |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(target => target.ShotKey).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 244 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: targets.Select(target => target.ShotKey) |
| 244 | local-declaration | 지역 변수를 선언합니다: var keys = targets.Select(target => target.ShotKey).ToHashSet(StringComparer.OrdinalIgnoreCase); |
| 244 | variable-initializer | 변수의 초기값을 지정합니다: keys = targets.Select(target => target.ShotKey).ToHashSet(StringComparer.OrdinalIgnoreCase) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allPlan.ReviewPoints.Where(point => keys.Contains(point.ShotKey)).ToArray() |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: allPlan.ReviewPoints.Where(point => keys.Contains(point.ShotKey)) |
| 245 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: keys.Contains(point.ShotKey) |
| 245 | local-declaration | 지역 변수를 선언합니다: var points = allPlan.ReviewPoints.Where(point => keys.Contains(point.ShotKey)).ToArray(); |
| 245 | variable-initializer | 변수의 초기값을 지정합니다: points = allPlan.ReviewPoints.Where(point => keys.Contains(point.ShotKey)).ToArray() |
| 246 | local-declaration | 지역 변수를 선언합니다: var correction = request.Mode switch { "ROUGH" => new ST_REVIEW_CORRECTION_PLAN(EN_REVIEW_CORRECTION_RULE.Rough, request.UseHeadCellScope ? EN_REVIEW_CORRECTION_SCOPE.HeadCell : EN_REVIEW_CORRECTION_SCOPE.Head, allPlan.Points), "F |
| 246 | switch-expression | 값별 결과식을 선택합니다: request.Mode switch { "ROUGH" => new ST_REVIEW_CORRECTION_PLAN(EN_REVIEW_CORRECTION_RULE.Rough, request.UseHeadCellScope ? EN_REVIEW_CORRECTION_SCOPE.HeadCell : EN_REVIEW_CORRECTION_SCOPE.Head, allPlan.Points), "FINE" => new ST_RE |
| 246 | variable-initializer | 변수의 초기값을 지정합니다: correction = request.Mode switch { "ROUGH" => new ST_REVIEW_CORRECTION_PLAN(EN_REVIEW_CORRECTION_RULE.Rough, request.UseHeadCellScope ? EN_REVIEW_CORRECTION_SCOPE.HeadCell : EN_REVIEW_CORRECTION_SCOPE.Head, allPlan.Points), "FINE" |
| 248 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_CORRECTION_PLAN(EN_REVIEW_CORRECTION_RULE.Rough, request.UseHeadCellScope ? EN_REVIEW_CORRECTION_SCOPE.HeadCell : EN_REVIEW_CORRECTION_SCOPE.Head, allPlan.Points) |
| 249 | conditional-expression | 조건에 따라 결과식을 선택합니다: request.UseHeadCellScope ? EN_REVIEW_CORRECTION_SCOPE.HeadCell : EN_REVIEW_CORRECTION_SCOPE.Head |
| 251 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ST_REVIEW_CORRECTION_PLAN(EN_REVIEW_CORRECTION_RULE.Fine, EN_REVIEW_CORRECTION_SCOPE.HeadCell, allPlan.Points, FineLineCount: request.FineLineCount) |
| 255 | return | 호출자에게 값 또는 제어를 반환합니다: return allPlan with { Points = points, CorrectionPlan = correction, InspectionMethod = request.InspectionMethod switch { "PtoP" => PointToPointInspectionMethod, "FLYING" => InspectionOnFlyMethod, _ => throw new ArgumentException(" |
| 257 | assignment | 값을 대상에 대입합니다: Points = points |
| 258 | assignment | 값을 대상에 대입합니다: CorrectionPlan = correction |
| 259 | assignment | 값을 대상에 대입합니다: InspectionMethod = request.InspectionMethod switch { "PtoP" => PointToPointInspectionMethod, "FLYING" => InspectionOnFlyMethod, _ => throw new ArgumentException("지원하지 않는 검사 방식입니다.", nameof(request)) } |
| 259 | switch-expression | 값별 결과식을 선택합니다: request.InspectionMethod switch { "PtoP" => PointToPointInspectionMethod, "FLYING" => InspectionOnFlyMethod, _ => throw new ArgumentException("지원하지 않는 검사 방식입니다.", nameof(request)) } |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new ArgumentException("지원하지 않는 검사 방식입니다.", nameof(request)) |
| 263 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: nameof(request) |
| 263 | throw | 예외를 발생/전달합니다: throw new ArgumentException("지원하지 않는 검사 방식입니다.", nameof(request)) |
| 265 | assignment | 값을 대상에 대입합니다: ResultType = request.Mode.Replace(' ', '_') |
| 265 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: request.Mode.Replace(' ', '_') |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["CreateSampleReviewRunPlan"]
 N0["L239 if"]
 M -->|포함| N0
 N1["L241 if"]
 M -->|포함| N1
 N2["L246 switch-expression"]
 M -->|포함| N2
 N3["L259 switch-expression"]
 M -->|포함| N3
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../../annotated/Drilling.UI/Menu/Menus/CMenuReview.SampleInspectionExecution.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
