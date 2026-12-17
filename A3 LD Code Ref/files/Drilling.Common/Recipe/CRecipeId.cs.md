# Drilling.Common/Recipe/CRecipeId.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | c685e8bb1d4a6561222c2760cabffde8882a1e21 |
| 원본 SHA256 | 78d8cfbdfa90c9f5c119c5766a4a4f671d67bb0b0513a112f431720ea822b867 |
| 파일 분류 | code |
| 원본 크기/행 | 391 bytes / 11 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CRecipeId.cs) |

## 파일의 역할과 읽는 순서

프로그램의 시작·구성·공유 타입 또는 빌드 연결에 사용됩니다. 아래 실제 선언·참조와 원본 근거를 확인합니다.

![파일 관계도](../../../diagrams/files/7456b50bcb518b2f3c5d.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CRecipeId | ClassDeclaration | 3–11 | CRecipeId |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| FromName | MethodDeclaration | L6–10 | string Drilling.Common.Recipe.CRecipeId.FromName(string?) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `FromName` · L6–10

[Drilling.Common/Recipe/CRecipeId.cs:6–10](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.Common/Recipe/CRecipeId.cs#L6-L10)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | string Drilling.Common.Recipe.CRecipeId.FromName(string?) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | string |
| 소속 타입 | source:Drilling.Common/Recipe/CRecipeId.cs:37:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| value | string? | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.File/ReviewOffset/CReviewOffsetFile.cs:1087–1087](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.File/ReviewOffset/CReviewOffsetFile.cs#L1087-L1087) | CRecipeId.FromName | False |
| [Drilling.UI/CRootView.cs:2871–2871](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/CRootView.cs#L2871-L2871) | CRecipeId.FromName | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:2472–2472](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L2472-L2472) | CRecipeId.FromName | False |
| [Drilling.UI/Menu/Menus/CMenuRecipe.cs:3192–3192](https://github.com/kjuws10-rgb/A3Drilling/blob/c685e8bb1d4a6561222c2760cabffde8882a1e21/Drilling.UI/Menu/Menus/CMenuRecipe.cs#L3192-L3192) | CRecipeId.FromName | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 8 | Path.GetFileName | resolved | string? System.IO.Path.GetFileName(string?) |
| 8 | .Trim | resolved | string string.Trim() |
| 9 | name.EndsWith | resolved | bool string.EndsWith(string, System.StringComparison) |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: Path.GetFileName(value?.Trim() ?? "") |
| 8 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: .Trim() |
| 8 | local-declaration | 지역 변수를 선언합니다: var name = Path.GetFileName(value?.Trim() ?? ""); |
| 8 | variable-initializer | 변수의 초기값을 지정합니다: name = Path.GetFileName(value?.Trim() ?? "") |
| 9 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: name.EndsWith(".csv", StringComparison.OrdinalIgnoreCase) |
| 9 | conditional-expression | 조건에 따라 결과식을 선택합니다: name.EndsWith(".csv", StringComparison.OrdinalIgnoreCase) ? name[..^4] : name |
| 9 | return | 호출자에게 값 또는 제어를 반환합니다: return name.EndsWith(".csv", StringComparison.OrdinalIgnoreCase) ? name[..^4] : name; |

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Recipe/CRecipeId.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
