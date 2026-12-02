# Drilling.Common/Review/CReviewMeasurementOffset.cs

| 항목 | 내용 |
| --- | --- |
| 원본 저장소 | https://github.com/kjuws10-rgb/A3Drilling.git |
| 원본 Commit | 20f78e62955134bfb69f97bca39bf93ccfaaa30f |
| 원본 SHA256 | 24233f0c7c233a1bbc70ff0306056e5582d509abe10756786fbd7c03bd29de61 |
| 파일 분류 | code |
| 원본 크기/행 | 1,066 bytes / 20 physical lines |
| 인코딩 | utf-8-sig |
| 검토 범위 | 구문/부분 의미 분석에서 추출한 사실. 동작·물리 단위·실장비 합격을 보증하지 않습니다. |
| 원본 링크 | [고정 Commit 원본](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewMeasurementOffset.cs) |

## 파일의 역할과 읽는 순서

리뷰 계획·측정·결과 해석 계층입니다. 물리 이동 좌표와 Vision 식별 패킷, 측정 저장의 역할을 별도로 확인합니다.

![파일 관계도](../../../diagrams/files/c4c1c4b0e77ad5a048ba.svg)

## 네임스페이스·타입·상속

| 타입 | 구분 | 원본 범위 | 선언/상속 |
| --- | --- | --- | --- |
| CReviewMeasurementOffset | ClassDeclaration | 10–20 | CReviewMeasurementOffset |

## 멤버 빠른 목록

| 이름 | 종류 | 범위 | 서명 |
| --- | --- | --- | --- |
| StageToDesign | MethodDeclaration | L12–19 | Drilling.Common.Review.ST_REVIEW_COORDINATE_OFFSET Drilling.Common.Review.CReviewMeasurementOffset.StageToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, double) |

## 멤버별 상세 계약·호출·처리 해설

### MethodDeclaration `StageToDesign` · L12–19

[Drilling.Common/Review/CReviewMeasurementOffset.cs:12–19](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CReviewMeasurementOffset.cs#L12-L19)

| 항목 | 실제 추출 값 |
| --- | --- |
| 서명 | Drilling.Common.Review.ST_REVIEW_COORDINATE_OFFSET Drilling.Common.Review.CReviewMeasurementOffset.StageToDesign(System.Collections.Generic.IReadOnlyDictionary<string, string>, double, double) |
| 접근/수식자 | Public / public, static |
| 반환/값 타입 | Drilling.Common.Review.ST_REVIEW_COORDINATE_OFFSET |
| 소속 타입 | source:Drilling.Common/Review/CReviewMeasurementOffset.cs:519:ClassDeclaration |

입력 계약:

| 이름 | 타입 | 전달 | 선택/기본값 |
| --- | --- | --- | --- |
| parameters | System.Collections.Generic.IReadOnlyDictionary<string, string> | None | False /  |
| stageXmm | double | None | False /  |
| stageYmm | double | None | False /  |

정적 호출자로 확인된 위치:

| 호출 파일/행 | 호출 표현식 | 런타임 분기 가능 |
| --- | --- | --- |
| [Drilling.Common/Review/CAutoFineReviewCoordinator.cs:137–137](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.Common/Review/CAutoFineReviewCoordinator.cs#L137-L137) | CReviewMeasurementOffset.StageToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs:331–331](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.ReviewData.Offset.cs#L331-L331) | CReviewMeasurementOffset.StageToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:3300–3300](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L3300-L3300) | CReviewMeasurementOffset.StageToDesign | False |
| [Drilling.UI/Menu/Menus/CMenuCorrection.cs:7887–7887](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/Drilling.UI/Menu/Menus/CMenuCorrection.cs#L7887-L7887) | CReviewMeasurementOffset.StageToDesign | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:28–28](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L28-L28) | CReviewMeasurementOffset.StageToDesign | False |
| [tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs:52–52](https://github.com/kjuws10-rgb/A3Drilling/blob/20f78e62955134bfb69f97bca39bf93ccfaaa30f/tests/ManualInspection/BackendReadHarness/FinalOffsetParityCases.cs#L52-L52) | CReviewMeasurementOffset.StageToDesign | False |

호출하는 대상과 해석 범위:

| 원본 행 | 표현식 | 분석 상태 | 대상/소스 위치 |
| --- | --- | --- | --- |
| 15 | ArgumentNullException.ThrowIfNull | resolved | void System.ArgumentNullException.ThrowIfNull(object?, string?) |
| 16 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 16 | double.IsFinite | resolved | bool double.IsFinite(double) |
| 17 | new InvalidOperationException | resolved | System.InvalidOperationException.InvalidOperationException(string?) |
| 18 | new | candidate | AmbiguousSourceDeclarationsOrProjectContainers |
| 18 | CScannerAxisTransform.ReadStageDirection | resolved | double Drilling.Common.Recipe.CScannerAxisTransform.ReadStageDirection(System.Collections.Generic.IReadOnlyDictionary<string, string>) · Drilling.Common/Recipe/CShotCoordinatePlanBuilder.cs:1279 |

본문의 실제 연산·분기·예외·반환 순서(원문 위치 순):

| 원본 행 | 종류 | 주석 해설 |
| --- | --- | --- |
| 15 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: ArgumentNullException.ThrowIfNull(parameters) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(stageXmm) |
| 16 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: double.IsFinite(stageYmm) |
| 16 | if | 조건에 따라 분기합니다: if (!double.IsFinite(stageXmm)&#124;&#124;!double.IsFinite(stageYmm)) |
| 17 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new InvalidOperationException("측정 Review 보정량이 유효한 mm 값이 아닙니다.") |
| 17 | throw | 예외를 발생/전달합니다: throw new InvalidOperationException("측정 Review 보정량이 유효한 mm 값이 아닙니다."); |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: new(stageXmm,stageYmm/CScannerAxisTransform.ReadStageDirection(parameters)) |
| 18 | call | 함수·델리게이트 또는 객체 생성자를 호출합니다: CScannerAxisTransform.ReadStageDirection(parameters) |
| 18 | return | 호출자에게 값 또는 제어를 반환합니다: return new(stageXmm,stageYmm/CScannerAxisTransform.ReadStageDirection(parameters)); |

제어 구문의 포함 구조(실제 실행 순서/CFG가 아닌 구문 탐색 그림):

```mermaid
flowchart TD
 M["StageToDesign"]
 N0["L16 if"]
 M -->|포함| N0
```

변경 전 점검: 입력/반환 타입, 위 호출자, 예외/취소 경로, 공유 상태와 저장·전송 소비자를 함께 확인합니다. 값의 단위나 물리 방향을 이름만으로 확정하지 않습니다.

## 구문·바인딩 한계

전체 WPF/벤더 SDK/프로젝트별 빌드 조건을 로드한 정식 빌드가 아닙니다. `resolved`는 이 부분 컴파일에서의 심볼 연결이며 virtual/interface/delegate/이벤트/Reflection/XAML의 실제 런타임 구현을 확정하지 않습니다. `candidate`와 `unresolved`는 후속 확인 대상으로 남깁니다.

## 원문 전체 주석 해설본

[원본 모든 행과 행별 해설 보기](../../../annotated/Drilling.Common/Review/CReviewMeasurementOffset.cs.annotated.txt)

원본을 빠뜨리거나 임의로 줄이지 않았습니다. `L000001 |` 표시는 원본 행 번호, `// 해설`은 별도 설명입니다. 실행용 소스가 아닌 문서입니다.

## 수정·재검증 체크

- 원본 Commit과 현재 작업 파일 SHA가 같은지 먼저 확인합니다. 다르면 이 문서를 과거 버전 자료로 취급합니다.
- 선언·직접 호출·이벤트/인터페이스 경계·설정 소비를 함께 확인합니다. 정적 연결의 빈 곳을 정상 경로로 추정하지 않습니다.
- 저장 형식/단위/식별자·재시도·취소·예외·롤백에 영향을 주는 변경은 상세 해설장과 호출자를 다시 검토합니다.
- 도구의 구문 추출과 별도 정적 추적 해설, 실제 빌드·시뮬레이션·실장비 검증 결과를 분리합니다.
