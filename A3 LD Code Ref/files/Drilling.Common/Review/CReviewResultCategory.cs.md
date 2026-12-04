# Drilling.Common/Review/CReviewResultCategory.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 1ae1e0ec14397888be6f3d084c575f7c210c34af |
| 원본 SHA256 | 0f1c8779d89b63830a1164f8d7a2848a1ebf0ef9bc18d7819ac3c90a59f47e20 |
| 파일 분류 | code |
| 원본 크기/행 | 728 bytes / 20 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewResultCategory.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../diagrams/files/1eb4f69c8f7b7c4bc33b.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewResultCategory | ClassDeclaration | 3–20 | CReviewResultCategory |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| ManualTypes | PropertyDeclaration | L5–6 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.CReviewResultCategory.ManualTypes |
| get_ManualTypes | GetAccessorDeclaration | L5–5 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.CReviewResultCategory.ManualTypes.get |
| Manual | MethodDeclaration | L8–16 | string? Drilling.Common.Review.CReviewResultCategory.Manual(string?) |
| Normalize | MethodDeclaration | L18–19 | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) |

## 멤버별 상세 계약·호출·처리 해설

### PropertyDeclaration `ManualTypes` · L5–6

[Drilling.Common/Review/CReviewResultCategory.cs:5–6](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewResultCategory.cs#L5-L6)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.CReviewResultCategory.ManualTypes |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/CReviewResultCategory.cs:37:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 6 | Array.AsReadOnly | resolved | System.Collections.ObjectModel.ReadOnlyCollection<string> System.Array.AsReadOnly<string>(string[]) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 6 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Array.AsReadOnly(new[] { "ALL_SHOT", "SELECT", "BEAM_INSPECTION", "ROUGH", "FINE" }) |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### GetAccessorDeclaration `get_ManualTypes` · L5–5

[Drilling.Common/Review/CReviewResultCategory.cs:5–5](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewResultCategory.cs#L5-L5)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | System.Collections.Generic.IReadOnlyList<string> Drilling.Common.Review.CReviewResultCategory.ManualTypes.get |
| 접근/수식자 | Public / get |
| 반환/값 타입 | System.Collections.Generic.IReadOnlyList<string> |
| 소속 타입 | source:Drilling.Common/Review/CReviewResultCategory.cs:37:ClassDeclaration |

현재 부분 분석에서 직접 연결된 호출자는 없습니다. XAML/이벤트/인터페이스·델리게이트·외부 진입을 추가 확인해야 하며, 미사용으로 판정한 것이 아닙니다.

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Manual` · L8–16

[Drilling.Common/Review/CReviewResultCategory.cs:8–16](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewResultCategory.cs#L8-L16)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string? Drilling.Common.Review.CReviewResultCategory.Manual(string?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string? |
| 소속 타입 | source:Drilling.Common/Review/CReviewResultCategory.cs:37:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| type | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewManager.cs:1583–1583](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewManager.cs#L1583-L1583) | CReviewResultCategory.Manual | False |
| [Drilling.Common/Review/CReviewManager.cs:1589–1589](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewManager.cs#L1589-L1589) | CReviewResultCategory.Manual | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:114–114](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L114-L114) | CReviewResultCategory.Manual | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:141–141](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L141-L141) | CReviewResultCategory.Manual | False |
| [Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs:145–145](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.File/ReviewResult/CReviewResultFile.Catalog.cs#L145-L145) | CReviewResultCategory.Manual | False |
| [Drilling.File/ReviewResult/CReviewResultFile.cs:143–143](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.File/ReviewResult/CReviewResultFile.cs#L143-L143) | CReviewResultCategory.Manual | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs:372–372](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L372-L372) | CReviewResultCategory.Manual | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs:502–502](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L502-L502) | CReviewResultCategory.Manual | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs:514–514](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.cs#L514-L514) | CReviewResultCategory.Manual | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:376–376](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L376-L376) | CReviewResultCategory.Manual | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | Normalize | resolved | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) · Drilling.Common/Review/CReviewResultCategory.cs:18 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Normalize(type) |
| 8 | switch-expression | 값별 결과식을 선택합니다: Normalize(type) switch { "SELECT" or "SELECT_SHOT" or "SELECT_LINE" or "ONE_SHOT" or "ONE_LINE" => "SELECT", "ALL_SHOT" => "ALL_SHOT", "BEAM_INSPECTION" => "BEAM_INSPECTION", "ROUGH" => "ROUGH", "FINE" => "FINE", _ => null } |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["Manual"]
 N0["L8 switch-expression"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

### MethodDeclaration `Normalize` · L18–19

[Drilling.Common/Review/CReviewResultCategory.cs:18–19](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewResultCategory.cs#L18-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Review.CReviewResultCategory.Normalize(string?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Review/CReviewResultCategory.cs:37:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| type | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CReviewManager.cs:1582–1582](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewManager.cs#L1582-L1582) | CReviewResultCategory.Normalize | False |
| [Drilling.Common/Review/CReviewResultCategory.cs:8–8](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.Common/Review/CReviewResultCategory.cs#L8-L8) | Normalize | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:356–356](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L356-L356) | CReviewResultCategory.Normalize | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:364–364](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L364-L364) | CReviewResultCategory.Normalize | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:365–365](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L365-L365) | CReviewResultCategory.Normalize | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:366–366](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L366-L366) | CReviewResultCategory.Normalize | False |
| [Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs:383–383](https://github.com/kjuws10-rgb/A3Drilling/blob/1ae1e0ec14397888be6f3d084c575f7c210c34af/Drilling.UI/Menu/Menus/CMenuReview.SampleResultEdit.cs#L383-L383) | CReviewResultCategory.Normalize | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 19 | (type ?? "").Trim().Replace('-', '_').Replace(' ', '_').ToUpperInvariant | resolved | string string.ToUpperInvariant() |
| 19 | (type ?? "").Trim().Replace('-', '_').Replace | resolved | string string.Replace(char, char) |
| 19 | (type ?? "").Trim().Replace | resolved | string string.Replace(char, char) |
| 19 | (type ?? "").Trim | resolved | string string.Trim() |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (type ?? "").Trim().Replace('-', '_').Replace(' ', '_').ToUpperInvariant() |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (type ?? "").Trim().Replace('-', '_').Replace(' ', '_') |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (type ?? "").Trim().Replace('-', '_') |
| 19 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: (type ?? "").Trim() |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Review/CReviewResultCategory.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
